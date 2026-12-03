# Evidence: Containerizing the payments API and scanning the image in CI

**Date:** 2026-11-05
**Ticket:** TKT-008 (PR #45)
**Objective:** Package the payments API as a container image, remove the
vulnerabilities that have a fix, and make CI block any pull request that
introduces a fixable HIGH or CRITICAL vulnerability.

## Results

| # | Test | Result |
|---|---|---|
| 1 | First image (`python:3.12`, Flask 2.2.2) scanned with Trivy | ❌ 578 HIGH/CRITICAL (16 CRITICAL), 1.62 GB |
| 2 | Slim base image and patched Flask/Werkzeug | ✅ 46 HIGH, 0 CRITICAL, 0 with a fix available, 200 MB |
| 3 | Checkov scan of the new Dockerfile | ❌ 2 findings (runs as root, no healthcheck) → fixed |
| 4 | Container runs as a non-root user and reports healthy | ✅ `appuser`, `(healthy)` |
| 5 | CI with a vulnerable Flask reintroduced (commit `c407679`) | ✅ `build-and-scan` failed with exit code 1 |
| 6 | CI after reverting the test (commit `b515f9f`) | ✅ All checks passed |

## Test 1: first image

The API (`app/payments-api/`) was handed over with `Flask==2.2.2` and
`Werkzeug==2.2.2`. First Dockerfile: `FROM python:3.12`, install the
requirements, copy the code, run `python app.py`.

```
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.74.0 image \
  --severity HIGH,CRITICAL payments-api:0.2
```

| Target | Packages | HIGH | CRITICAL |
|---|---|---|---|
| OS (Debian 13.7) | 469 | 559 | 16 |
| Python libraries | 7 | 3 | 0 |

| Library | CVE | Installed | Fixed in |
|---|---|---|---|
| Flask | CVE-2023-30861 | 2.2.2 | 2.2.5, 2.3.2 |
| Werkzeug | CVE-2023-25577 | 2.2.2 | 2.2.3 |
| Werkzeug | CVE-2024-34069 | 2.2.2 | 3.0.3 |

99 % of the findings came from the base image, not from the application.

## Test 2: slim base image and patched libraries

- `FROM python:3.12` → `FROM python:3.12-slim`
- `Flask==3.0.3`, `Werkzeug==3.0.6`. Werkzeug 3 requires Flask 3, so both
  were upgraded together.

| | Before (0.2) | After (0.3) |
|---|---|---|
| Image size on disk | 1.62 GB | 200 MB |
| OS packages | 469 | 87 |
| HIGH + CRITICAL | 578 (16 CRITICAL) | 46 (0 CRITICAL) |
| HIGH + CRITICAL with a fix available (`--ignore-unfixed`) | — | 0 |
| Vulnerable Python libraries | 3 | 0 |

`GET /health` returned `{"status":"ok"}` after the change.

## Test 3: Checkov findings on the Dockerfile

The existing Checkov job scans the whole repository and picked up the new
Dockerfile:

```
CKV_DOCKER_3: "Ensure that a user for the container has been created"   FAILED
CKV_DOCKER_2: "Ensure that HEALTHCHECK instructions have been added"   FAILED
```

Both were fixed instead of skipped:

```dockerfile
RUN useradd --create-home --uid 10001 appuser
USER appuser
HEALTHCHECK --interval=30s --timeout=3s --retries=3 CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')" || exit 1
```

The healthcheck uses Python because the slim image does not include `curl`.

## Test 4: non-root and healthy

```
docker exec payments whoami   → appuser
docker ps                     → Up ... (healthy)
```

## Tests 5 and 6: CI blocks a vulnerable dependency

Workflow `.github/workflows/container-ci.yml` builds the image and runs Trivy
0.74.0 (pinned) with `--severity HIGH,CRITICAL --ignore-unfixed --exit-code 1`,
with read-only permissions.

| Commit | Change | `build-and-scan` |
|---|---|---|
| `dd77ef5` | Non-root user and healthcheck | ✅ Passed |
| `c407679` | Test: `Flask==2.2.2`, `Werkzeug==2.2.2` | ❌ Failed, exit code 1 |
| `b515f9f` | Revert of the test | ✅ Passed |

## Findings

1. **The base image is the largest attack surface.** 575 of 578 findings
   came from Debian packages the API never uses. Choosing a slim image removed
   382 packages and 88 % of the size.
2. **Patching one library can require upgrading another.** The Werkzeug fix
   needs version 3, which only works with Flask 3. The upgrade was tested by
   calling the API, not only by scanning it.
3. **Only fixable findings block.** 46 HIGH findings remain in Debian packages
   with no fix released. Blocking on them would block every pull request
   without anything the author can change.
4. **Two scanners, two kinds of problems.** Trivy found known vulnerabilities
   in installed software. Checkov found insecure configuration in the
   Dockerfile (root user, no healthcheck). Neither would have found the other's
   issues.
5. **A green check proves nothing until it has been seen red.** The block was
   verified by reintroducing the vulnerable versions in the pull request and
   reverting them afterwards.

## Known limitations

- The API runs on Flask's development server. A production WSGI server
  (for example gunicorn) is pending.
- The image is not stored in a registry yet (next phase: Azure Container
  Registry).
- Pending confirmation: `build-and-scan` listed as a required status check in
  the `protect-main` ruleset.