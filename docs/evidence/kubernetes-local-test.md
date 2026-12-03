# Evidence: Running the payments API on a local Kubernetes cluster

**Dates:** 2026-12-02 and 2026-12-03
**Objective:** Deploy the payments API image from TKT-008 to Kubernetes and
verify self-healing, scaling, drift from the manifest, a failed rollout and its
rollback.

## Environment

- Docker Desktop 4.101.0 with its built-in Kubernetes cluster (kubeadm, one
  node): `docker-desktop`, Kubernetes v1.36.1. Runs on the workstation, no
  Azure cost.
- Image `payments-api:1.0`, built from `app/payments-api` (198 MB). It exists
  only on the workstation; no registry is used yet.
- Manifest: [`k8s/payments-api.yaml`](../../k8s/payments-api.yaml).

## Results

| # | Test | Result |
|---|---|---|
| 1 | Manifest scanned with Checkov 3.2.20 (same version as CI) | ✅ 87 passed, 0 failed, 2 skipped with justification |
| 2 | `kubectl apply` | ✅ Namespace, Deployment, Service and NetworkPolicy created |
| 3 | API reached through the Service | ✅ `/health` and `/payments/42` answered |
| 4 | Pod deleted on purpose | ✅ The Deployment created a new pod in seconds |
| 5 | Scaled to 3 replicas with `kubectl scale` | ✅ 2 pods added, the existing one kept |
| 6 | `kubectl apply` of the unchanged manifest after test 5 | ✅ Back to 1 replica: the manifest wins |
| 7 | Rollout of an image that does not exist (`payments-api:9.9`) | ✅ New pod failed with `ImagePullBackOff`; the old pod kept serving |
| 8 | `kubectl rollout undo` | ✅ Back to `payments-api:1.0`, broken pod removed |

## The manifest

| Object | Purpose |
|---|---|
| Namespace `payments` | Keeps the API out of `default` |
| Deployment | 1 replica of `payments-api:1.0`. Non-root user (UID 10001), read-only root filesystem, no privilege escalation, all capabilities dropped, seccomp `RuntimeDefault`, no service account token, CPU and memory requests and limits, readiness and liveness probes on `/health` |
| Service | Stable address inside the cluster: port 80 to container port 5000 |
| NetworkPolicy | Only TCP 5000 is allowed into the pods |

## Test 1: Checkov

The first scan failed one check:

```
CKV2_K8S_6: "Minimize the admission of pods which lack an associated NetworkPolicy"
```

Fixed by adding the NetworkPolicy. Second scan:

```
kubernetes scan results:
Passed checks: 87, Failed checks: 0, Skipped checks: 2
```

| Skipped check | Reason (annotation on the Deployment) |
|---|---|
| CKV_K8S_15: image pull policy `Always` | The image is not in any registry; `Always` would force a pull that fails |
| CKV_K8S_43: image pinned by digest | A local image has no registry digest. Pin by digest once it is published |

## Tests 2 and 3: deploy and reach the API

```
kubectl apply -f k8s\payments-api.yaml
namespace/payments created
deployment.apps/payments-api created
service/payments-api created
networkpolicy.networking.k8s.io/payments-api created

kubectl get pods -n payments
NAME                           READY   STATUS    RESTARTS   AGE
payments-api-644bc669c-5sjq8   0/1     Running   0          2s
```

`0/1` means the container started but the readiness probe had not passed yet.
It reached `1/1` a few seconds later.

```
kubectl port-forward -n payments svc/payments-api 8080:80

GET http://localhost:8080/health      → {"status":"ok"}
GET http://localhost:8080/payments/42 → {"amount":130000,"currency":"COP","id":"42","status":"approved"}
```

## Test 4: self-healing

```
kubectl get pods -n payments
payments-api-644bc669c-5sjq8   1/1   Running   0   17m

kubectl delete pod -n payments -l app=payments-api
pod "payments-api-644bc669c-5sjq8" deleted from payments namespace

kubectl get pods -n payments
payments-api-644bc669c-zln4k   1/1   Running   0   31s
```

A new pod with a new name, not the same pod restarted. The Deployment keeps the
number of replicas, not specific pods.

## Tests 5 and 6: scaling and drift

```
kubectl scale deployment payments-api -n payments --replicas=3

payments-api-644bc669c-87xbp   1/1   Running   0   14s
payments-api-644bc669c-h4rld   1/1   Running   0   14s
payments-api-644bc669c-zln4k   1/1   Running   0   3m7s
```

The manifest still said `replicas: 1`, so the cluster no longer matched the
code. Applying the manifest again:

```
kubectl apply -f k8s\payments-api.yaml
kubectl get pods -n payments
payments-api-644bc669c-zln4k   1/1   Running   0   4m23s
```

The two new pods were removed. `kubectl apply` reported the Deployment as
`unchanged` even though it scaled it down, so the pod list, not that message,
is the evidence.

## Tests 7 and 8: failed rollout and rollback

```
kubectl set image deployment/payments-api -n payments payments-api=payments-api:9.9

kubectl get pods -n payments
payments-api-644bc669c-zln4k   1/1   Running        0   11m
payments-api-975678778-qh2ss   0/1   ErrImagePull   0   3m20s
```

`kubectl describe pod`, events section:

```
Normal   Scheduled  Successfully assigned payments/payments-api-975678778-qh2ss to docker-desktop
Normal   Pulling    (x5 over 3m21s)  Pulling image "payments-api:9.9"
Warning  Failed     (x5 over 3m21s)  Failed to pull image "payments-api:9.9": Error response from daemon:
                                     pull access denied for payments-api, repository does not exist or may require 'docker login'
Warning  Failed     Error: ErrImagePull
Normal   BackOff    (x12 over 3m20s) Back-off pulling image "payments-api:9.9"
Warning  Failed     Error: ImagePullBackOff
```

Root cause: the tag does not exist locally, so the node tried Docker Hub, where
the repository does not exist either. During the whole test the old pod stayed
`1/1 Running`: a rolling update does not remove the old version until the new
one is ready.

```
kubectl rollout undo deployment/payments-api -n payments
Warning: resource deployments/payments-api was previously managed with 'kubectl apply'.
Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation ...
deployment.apps/payments-api rolled back

kubectl get pods -n payments
payments-api-644bc669c-zln4k   1/1   Running   1 (10m ago)   21h
```

The restart count of 1 comes from the workstation being restarted between the
two days, not from the rollback.

## Findings

1. **Kubernetes keeps a desired state, not specific containers.** Deleting a
   pod produced a new one; scaling added only the missing pods.
2. **Imperative changes are drift.** `kubectl scale` and `kubectl set image`
   changed the cluster without changing the manifest. The next `apply`
   overwrote the scale change. Changes belong in the manifest, through a pull
   request.
3. **A bad rollout did not cause downtime.** The readiness probe kept the
   broken version out and the old pod kept serving.
4. **Diagnosis path:** `get pods` (state) → `describe pod` (events) → the
   `Failed` event gives the cause.
5. **`rollout undo` is the fast fix, the manifest is the lasting one.** kubectl
   warned that the rollback does not update the record `apply` uses. In a real
   incident, roll back first, then make the manifest match.

## Known limitations

- Docker Desktop's network plugin does not enforce NetworkPolicy. The policy is
  declared for clusters that do, such as AKS with Azure CNI or Calico.
- The image is not in a registry, so it cannot be pinned by digest or pulled by
  another cluster.
- Access is through `kubectl port-forward`; there is no Ingress.
- The API still runs on Flask's development server (see TKT-008).
