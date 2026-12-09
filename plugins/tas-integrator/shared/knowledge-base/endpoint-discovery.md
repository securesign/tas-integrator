# Endpoint Discovery

Shared endpoint discovery and health-check procedures used by all scan skills.
Platform-specific discovery sources (CI/CD variables, pipeline environment
blocks) are documented in each skill's `detailed-scan-reference.md`.

---

## Kubernetes / OpenShift CRD Discovery

Before asking the user for a namespace, if `kubectl` is available, inspect the
active Kubernetes context namespace read-only. If it is unset, use the
`trusted-artifact-signer` namespace. If TAS resources are found there, use that
namespace. If not, ask: "Is TAS deployed in a Kubernetes/OpenShift namespace?
If so, which one?" Use a user-provided namespace when supplied. If no namespace
is available, skip this source and continue with CI/CD, pipeline, and RHEL
discovery.

With a selected namespace, extract endpoints from individual component CRD
status fields:

```bash
REKOR_URL=$(kubectl get rekor -n {{namespace}} \
  -o jsonpath='{.items[0].status.url}')
FULCIO_URL=$(kubectl get fulcio -n {{namespace}} \
  -o jsonpath='{.items[0].status.url}')
TUF_URL=$(kubectl get tuf -n {{namespace}} \
  -o jsonpath='{.items[0].status.url}')
TSA_URL=$(kubectl get timestampauthority -n {{namespace}} \
  -o jsonpath='{.items[0].status.url}')
# Append /api/v1/timestamp if not already present (for older operator versions)
[[ -n "$TSA_URL" && "$TSA_URL" != */api/v1/timestamp ]] && TSA_URL="${TSA_URL}/api/v1/timestamp"
```

---

## RHEL Configuration

Check for the `/etc/rhtas/` directory to detect an Ansible-deployed TAS
instance.

---

## Endpoint Health Checks

Run a health check for every discovered endpoint:

| Component | Health Check | Expected |
|-----------|-------------|----------|
| Fulcio | `GET {{fulcio_url}}/healthz` | HTTP 200 |
| Rekor | `GET {{rekor_url}}/api/v1/log` | HTTP 200 |
| TSA | `GET {{tsa_url}}/certchain` | HTTP 200 |
| TUF | `GET {{tuf_url}}/root.json` | HTTP 200 |

Store pass/fail for each endpoint check. A discovered URL alone is not a
health-check pass.
