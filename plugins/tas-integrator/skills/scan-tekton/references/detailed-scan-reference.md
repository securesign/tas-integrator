# Tekton detailed scan reference

This file preserves detailed discovery, endpoint, signing-mode, provider, blueprint, and example material. The main skill contains the compact operational workflow; load this reference when deeper implementation detail is needed.

### Step 1 — Discover Tekton Resources

**From YAML files:**

1. Parse all YAML documents from the provided file paths or directory.
2. Identify Tekton resources by `apiVersion` (`tekton.dev/v1`, `tekton.dev/v1beta1`)
   and `kind` (`Pipeline`, `PipelineRun`, `Task`, `TaskRun`, `ClusterTask`).
3. For each resource, extract:
   - `metadata.name` — resource name
   - `metadata.namespace` — resource namespace (if set)
   - `spec.serviceAccountName` — service account binding (PipelineRun/TaskRun)
   - `spec.tasks` or `spec.steps` — task/step definitions
4. Record the total resource count by kind.

**From cluster:**

1. Query the Tekton namespace for resources:
   ```bash
   kubectl get pipelines -n {{tekton_namespace}} -o yaml
   kubectl get pipelineruns -n {{tekton_namespace}} -o yaml --sort-by=.metadata.creationTimestamp
   kubectl get tasks -n {{tekton_namespace}} -o yaml
   kubectl get clustertasks -o yaml 2>/dev/null
   ```
2. Extract the same fields as the YAML file path.
3. Record Tekton Pipelines controller version if available:
   ```bash
   kubectl get deploy tekton-pipelines-controller -n tekton-pipelines \
     -o jsonpath='{.spec.template.spec.containers[0].image}' 2>/dev/null
   ```

### Step 2 — Check for Tekton Chains

Detect whether Tekton Chains is deployed on the cluster:

```bash
kubectl get deploy tekton-chains-controller -n tekton-chains 2>/dev/null
```

If Tekton Chains is present:
- Record the Chains controller image version.
- Check Chains configuration for signing backend:
  ```bash
  kubectl get configmap chains-config -n tekton-chains -o yaml 2>/dev/null
  ```
- Look for `artifacts.taskrun.format`, `artifacts.taskrun.storage`,
  `transparency.enabled`, and `signers.x509.fulcio.enabled` settings.
- When Chains handles signing automatically, explicit `cosign sign` steps in
  pipelines may not be required. Record this as evidence for SIGN-001 evaluation.

### Step 3 — Scan Pipeline and Task Definitions

1. For each Pipeline, inspect the `tasks` array and resolve referenced Tasks
   (by name or inline `taskSpec`).
2. For each Task (standalone or embedded), inspect every step's `script`,
   `command`, `args`, and `env` fields.
3. Search for existing TAS-related patterns:

| Pattern | Indicates |
|---------|-----------|
| `cosign sign` | Signing step present |
| `cosign verify` | Verification step present |
| `cosign attest` | Attestation step present |
| `cosign initialize` | TUF initialization |
| `--fulcio-url` | Fulcio endpoint config |
| `--rekor-url` | Rekor endpoint config |
| `--oidc-issuer` | OIDC issuer config |
| `--identity-token` | Identity token injection |
| `--use-signing-config=false` | Explicit URL mode (TUF disabled) |
| `COSIGN_REKOR_URL` | Rekor URL via environment variable |
| `SIGSTORE_ID_TOKEN` | Sigstore OIDC token variable |
| `syft`, `trivy`, `cyclonedx` | SBOM generation tool |
| `cosign attest --type=slsaprovenance` | SLSA provenance attestation |

4. **Detect current signing-config mode** in existing pipelines:
   - If `cosign initialize` found AND no `--use-signing-config=false` → **Current mode: TUF**
   - If `--use-signing-config=false` is present on the signing command with explicit service URL flags → **Current mode: Explicit URLs**
   - If explicit `--fulcio-url`/`--rekor-url` flags appear without `cosign initialize` → **Current mode: Explicit URLs**
   - If `cosign sign` found but neither pattern detected → **Current mode: Unknown** (legacy/non-standard)
   - If Tekton Chains handles signing → **Current mode: Chains** (automatic)
   - If no `cosign` commands found and no Chains → **Current mode: None** (no existing integration)

5. Store the total pipelines/tasks scanned, which patterns matched in which
   resources, whether signing/verification/attestation steps exist, and the
   **detected current mode**.

### Step 4 — Scan OIDC and Service Account Configuration

1. **Kubernetes service account token projection:**
   Scan PipelineRun/TaskRun specs and Task step definitions for projected
   volumes with `serviceAccountToken` source:

   ```yaml
   volumes:
     - name: oidc-token
       projected:
         sources:
           - serviceAccountToken:
               audience: sigstore
               expirationSeconds: 3600
               path: oidc-token
   ```

   Record: volume name, audience value, expiration, and mount path.

2. **ServiceAccount bindings:**
   Check `spec.serviceAccountName` on PipelineRun and TaskRun resources.
   If a specific service account is bound, record its name for RBAC analysis.

3. **Mounted token files:**
   Search for volume mounts referencing common OIDC token paths:
   - `/var/run/sigstore/cosign/oidc-token`
   - `/var/run/secrets/tokens/`
   - `/var/run/spire/sockets/`

4. **External OIDC provider:**
   Search task step scripts for `curl` commands targeting token endpoints
   (e.g., `protocol/openid-connect/token`). Record the OIDC issuer URL and
   grant type.

5. **Environment variable injection:**
   Check task step `env` arrays and Pipeline/Task `params` for TAS-related
   variables:

   | Variable | Indicates |
   |----------|-----------|
   | `SIGSTORE_ID_TOKEN` | Pre-configured identity token |
   | `COSIGN_OIDC_CLIENT_ID` | OIDC client ID |
   | `TAS_OIDC_ISSUER`, `OIDC_ISSUER` | OIDC issuer URL |
   | `TAS_FULCIO_URL` | Fulcio endpoint |
   | `TAS_REKOR_URL`, `COSIGN_REKOR_URL` | Rekor endpoint |
   | `TAS_TUF_URL` | TUF endpoint |
   | `TAS_TSA_URL` | TSA endpoint |

### Step 5 — Detect TAS Endpoints

Discover TAS endpoint URLs. Use explicit overrides from the input parameters
if provided. Otherwise, attempt auto-detection in this order:

#### 5a — From Tekton Pipeline/Task Environment

Map TAS endpoints from the environment variables and parameters discovered
in Step 4:

| Variable | Set |
|----------|-----|
| `TAS_REKOR_URL` or `COSIGN_REKOR_URL` | Set `rekor_url` |
| `TAS_FULCIO_URL` | Set `fulcio_url` |
| `TAS_TUF_URL` | Set `tuf_url` |
| `TAS_TSA_URL` | Set `tsa_url` |
| `TAS_OIDC_ISSUER` or `OIDC_ISSUER` | Set `oidc_issuer` |
| `TAS_OIDC_CLIENT_ID` or `OIDC_CLIENT_ID` | Set `oidc_client_id` |

#### 5b — From Kubernetes / OpenShift

Before asking the user for a namespace, if `kubectl` is available, inspect the
active Kubernetes context namespace read-only. If it is unset, use the
`trusted-artifact-signer` namespace. If TAS resources are found there, use
that namespace. If not, ask: "Is TAS deployed in a Kubernetes/OpenShift
namespace? If so, which one?" Use a user-provided namespace when supplied. If
no namespace is available, skip this source.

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

#### 5c — From RHEL Configuration

If the Tekton runner host is RHEL-based, check for the `/etc/rhtas/` directory
to detect an Ansible-deployed TAS instance.

#### 5d — Endpoint Health Checks

Run a health check for every discovered endpoint:

| Component | Health Check | Expected |
|-----------|-------------|----------|
| Fulcio | `GET {{fulcio_url}}/healthz` | HTTP 200 |
| Rekor | `GET {{rekor_url}}/api/v1/log` | HTTP 200 |
| TSA | `GET {{tsa_url}}/certchain` | HTTP 200 |
| TUF | `GET {{tuf_url}}/root.json` | HTTP 200 |

Store pass/fail for each endpoint check.

#### 5e — OIDC Provider Type Detection

Classify the detected OIDC provider:

| Pattern | Provider Type | Notes |
|---------|--------------|-------|
| Kubernetes service account token projection | `kubernetes` | Native K8s OIDC; cluster issuer must be registered in Fulcio |
| Contains `/realms/` or `/auth/realms/` | `keycloak` | Keycloak, RHBK, or Red Hat SSO |
| SPIFFE socket or SPIRE agent reference | `spiffe` | SPIFFE workload identity |
| Tekton Chains controller present | `chains` | Automatic signing via Chains |
| Contains `googleapis.com` or `accounts.google.com` | `google` | Google OAuth |
| Contains `login.microsoftonline.com` or `sts.windows.net` | `microsoft` | Microsoft Entra ID |
| Contains `.amazonaws.com` | `aws-sts` | Amazon Security Token Service |
| Other | `generic` | Generic OIDC provider |

Record `oidc_provider_type` for use in Step 8b blueprint generation.

### Step 6 — Evaluate Gap Detection Rules

Run all 25 rules from [shared/knowledge-base/gap-detection-rules.md](../../../shared/knowledge-base/gap-detection-rules.md)
against the data collected in Steps 1–5. Record for each rule:

| Field | Value |
|-------|-------|
| `rule_id` | Rule identifier (e.g. `INFRA-001`) |
| `category` | Rule category code |
| `severity` | `Critical`, `High`, `Medium`, or `Low` |
| `status` | `pass`, `fail`, or `skip` |
| `details` | One-line finding |

#### Rule Evaluation Sources

| Rule Category | Evaluate Using |
|---------------|----------------|
| `INFRA` | Use Step 5 endpoint discovery and health checks |
| `OIDC` | Use Step 4 OIDC patterns + Step 5 environment variables + Step 5e provider type |
| `SIGN` | Use Step 3 pipeline patterns + Step 2 Chains detection |
| `VERIFY` | Use Step 3 pipeline patterns |
| `POLICY` | Use Step 5b Kubernetes CRD check (if available) |
| `SUPPLY` | Use Step 3 pipeline patterns (SBOM tools, attestation commands) |

**OIDC-005 Evaluation for Tekton:**
- `pass` if Kubernetes service account token projection detected with audience
- `pass` if Keycloak/RHBK token acquisition detected with issuer and client ID
- `pass` if SPIFFE/SPIRE identity detected
- `fail` if no OIDC token source detected
- Include the detected provider type in the `details` field

**SIGN-001 Evaluation for Tekton:**
- `pass` if `cosign sign` command found in any task step
- `pass` if Tekton Chains is deployed and configured for signing
- `fail` if neither explicit signing steps nor Chains detected

Mark rules as `skip` when the required data source is unavailable (e.g., no
`kubectl` access for POLICY rules, file-only scan for endpoint checks).

### Step 7 — Compute Confidence Scores

Compute confidence scores using the weights from
[shared/knowledge-base/gap-detection-rules.md](../../../shared/knowledge-base/gap-detection-rules.md):

| Score | Weight | Calculation |
|-------|--------|-------------|
| Detection | 40% | Passed INFRA + OIDC rules / total INFRA + OIDC rules |
| Compatibility | 30% | Passed SIGN + VERIFY rules / total SIGN + VERIFY rules |
| Overall | 30% | All passed rules (including POLICY + SUPPLY) / total rules |

Convert the weighted percentages to labels:

| Percentage | Label |
|------------|-------|
| 80–100% | `High` |
| 50–79% | `Medium` |
| 0–49% | `Low` |

Store `overall_confidence`/`overall_details`,
`detection_confidence`/`detection_details`, and
`compatibility_confidence`/`compatibility_details`.

### Step 8 — Generate Blueprint Data

Build the blueprint data object for the `export-blueprint` skill.

#### 8a — Header Data

Set from scan results:

| Field | Source |
|-------|--------|
| `scan_timestamp` | Current ISO 8601 timestamp |
| `environment_type` | Auto-detected: `openshift`, `rhel`, or `kubernetes` |
| `cicd_platform` | `tekton` |
| `agent_version` | Read from [.claude-plugin/plugin.json (plugin version metadata) |
| `overall_confidence` | Step 7 |
| `overall_details` | Step 7 |
| `detection_confidence` | Step 7 |
| `detection_details` | Step 7 |
| `compatibility_confidence` | Step 7 |
| `compatibility_details` | Step 7 |
| `executive_summary` | Generated summary of scan findings |

#### 8b — Platform Data

Fill Tekton-specific placeholders:

| Placeholder | Source |
|-------------|--------|
| `tekton_version_status` | Set from Step 1 — `OK` if controller version detected, `Unknown` otherwise |
| `tekton_version_details` | Set from Step 1 — Tekton Pipelines controller version string |
| `chains_status` | Set from Step 2 — `OK` if Chains deployed, `Not deployed` otherwise |
| `chains_details` | Set from Step 2 — Chains config (signing backend, transparency) |
| `network_status` | Set from Step 5d — `OK` if all endpoints reachable |
| `network_details` | Set from Step 5d — summarize reachable/unreachable endpoints |
| `tas_server_status` | Set from Step 5 — `OK` if at least Fulcio + Rekor detected |
| `tas_server_details` | Set from Step 5 — include deployment method and endpoints |
| `cosign_cli_status` | Set from Step 6 INFRA-006 — `OK` if passed, `Unknown` if skipped, `Missing` if failed |
| `cosign_cli_details` | Set from Step 6 INFRA-006 — version string if passed; `Cannot verify remotely — ensure cosign is available in task images` if skipped; `cosign CLI not found — use registry.redhat.io/rhtas/cosign-rhel9:latest task image` if failed |
| `oidc_status` | Set from Step 6 OIDC rules — `OK` if OIDC-001 and OIDC-002 pass |
| `oidc_details` | Set from Step 6 — include OIDC issuer, client ID, and provider type |
| `service_account_name` | Set from Step 4 — add one row per bound service account |
| `service_account_namespace` | Set from Step 4 — namespace of the service account |
| `service_account_description` | Set from Step 4 — describe purpose and RBAC bindings |

##### Pipeline & Validation Placeholders

| Placeholder | Source |
|-------------|--------|
| `signing_task_snippet` | Generate Tekton Task YAML for signing using detected endpoints |
| `verification_task_snippet` | Generate Tekton Task YAML for verification |
| `attestation_task_snippet` | Generate Tekton Task YAML for attestation |
| `full_pipeline_example` | Generate complete Tekton Pipeline combining all tasks |
| `validation_command` | Add one row per validation command |
| `validation_purpose` | Describe command purpose |
| `validation_expected` | Describe expected output |
| `checklist_item` | Add one row per post-integration checklist item |

#### Tekton Task YAML Snippet Generation

Generate Tekton Task YAML snippets using patterns from
[shared/knowledge-base/cosign-signing-patterns.md](../../../shared/knowledge-base/cosign-signing-patterns.md) and
[shared/knowledge-base/oidc-setup.md](../../../shared/knowledge-base/oidc-setup.md) (Tekton section).

Tekton pipelines on Kubernetes can use projected service account tokens
for OIDC. For Keycloak-based setups, include a token acquisition step.

---

**Mode Selection: TUF Mode vs Explicit URL Mode**

Choose which mode to generate based on existing configuration, TUF availability, and user preference.

**Priority order (highest to lowest):**

| Priority | Condition | Mode | Reason |
|----------|-----------|------|--------|
| 1 | User explicitly asks for `--use-signing-config=false` or "explicit URLs" | **Explicit URL Mode** | Honor user override request |
| 2 | Existing pipelines use TUF mode (`cosign initialize` detected) | **TUF Mode** | Preserve current configuration |
| 3 | Existing pipelines use Explicit URL mode (`--use-signing-config=false` detected) | **Explicit URL Mode** | Preserve current configuration |
| 4 | Tekton Chains handles signing | **Chains Mode** | Preserve automatic signing |
| 5 | No existing integration + TUF endpoint detected | **TUF Mode (Recommended)** | Greenfield - use best practice |
| 6 | No existing integration + TUF NOT detected | **Explicit URL Mode** | TUF unavailable, fallback required |

**Decision Logic:**

1. Check if user explicitly requested explicit URL mode in their query
   - If yes → **Use Explicit URL Mode** (override everything)
2. Check `current_mode` from Step 3 pipeline scanning:
   - If `TUF` → **Use TUF Mode** (preserve existing)
   - If `Explicit URLs` → **Use Explicit URL Mode** (preserve existing)
   - If `Chains` → **Use Chains Mode** (preserve existing)
   - If `Unknown` or `None` → Continue to step 3
3. Check if `tuf_url` was discovered in Step 5:
   - If yes → **Use TUF Mode** (greenfield recommendation)
   - If no → **Use Explicit URL Mode** (fallback)

**Mode Recommendation Output:**

Use the shared [signing-mode blueprint section](../../../shared/knowledge-base/signing-mode-blueprint.md)
for the mode comparison, placeholders, and recommendation wording. Set
`{{ci_platform}}` to `Tekton Pipelines` and retain the Tekton-specific pipeline
snippets below.

---

**TUF Mode Snippets:**

Generate a Tekton Task for TUF initialization followed by signing. Use
Kubernetes service account token projection for OIDC:

```yaml
# REVIEW BEFORE RUNNING
apiVersion: tekton.dev/v1
kind: Task
metadata:
  name: tas-init-and-sign
spec:
  params:
    - name: image-ref
      type: string
      description: Fully qualified image reference to sign
    - name: tuf-url
      type: string
      description: TAS TUF mirror URL
    - name: tuf-root-checksum
      type: string
      description: Pinned TUF root checksum
  volumes:
    - name: oidc-token
      projected:
        sources:
          - serviceAccountToken:
              audience: trusted-artifact-signer
              expirationSeconds: 3600
              path: oidc-token
  steps:
    - name: init-tuf
      image: registry.redhat.io/rhtas/cosign-rhel9:latest
      env:
        - name: TUF_URL
          value: $(params.tuf-url)
        - name: TAS_TUF_ROOT_CHECKSUM
          value: $(params.tuf-root-checksum)
      script: |
        #!/usr/bin/env sh
        set -e
        rm -rf ~/.sigstore || true

        # Extract TAS server CA certificate
        TAS_HOST=$(echo "${TUF_URL}" | sed 's|^https://||' | cut -d/ -f1)
        echo | openssl s_client -showcerts -connect "${TAS_HOST}:443" 2>/dev/null \
            | sed -n '/BEGIN CERTIFICATE/,/END CERTIFICATE/p' > /tmp/tuf-ca.crt
        export SSL_CERT_FILE=/tmp/tuf-ca.crt
        export CURL_CA_BUNDLE=/tmp/tuf-ca.crt

        : "${TAS_TUF_ROOT_CHECKSUM:?Set the pinned TUF root checksum}"
        cosign initialize \
            --mirror="${TUF_URL}" \
            --root="${TUF_URL}/1.root.json" \
            --root-checksum="${TAS_TUF_ROOT_CHECKSUM}"
        echo "TUF initialized successfully"

    - name: sign-image
      image: registry.redhat.io/rhtas/cosign-rhel9:latest
      env:
        - name: IMAGE_REF
          value: $(params.image-ref)
      volumeMounts:
        - name: oidc-token
          mountPath: /var/run/sigstore/cosign
          readOnly: true
      script: |
        #!/usr/bin/env sh
        set -e
        export SSL_CERT_FILE=/tmp/tuf-ca.crt
        export CURL_CA_BUNDLE=/tmp/tuf-ca.crt
        export COSIGN_YES=true
        export COSIGN_OIDC_CLIENT_ID=trusted-artifact-signer
        export SIGSTORE_ID_TOKEN=$(cat /var/run/sigstore/cosign/oidc-token)

        cosign sign "${IMAGE_REF}"
```

Generate a Tekton Task for verification (TUF mode):

```yaml
# REVIEW BEFORE RUNNING
apiVersion: tekton.dev/v1
kind: Task
metadata:
  name: tas-verify
spec:
  params:
    - name: image-ref
      type: string
      description: Fully qualified image reference to verify
    - name: certificate-identity
      type: string
      description: Expected certificate identity
    - name: certificate-oidc-issuer
      type: string
      description: Expected OIDC issuer in the certificate
  steps:
    - name: verify-image
      image: registry.redhat.io/rhtas/cosign-rhel9:latest
      env:
        - name: IMAGE_REF
          value: $(params.image-ref)
        - name: CERT_IDENTITY
          value: $(params.certificate-identity)
        - name: CERT_ISSUER
          value: $(params.certificate-oidc-issuer)
      script: |
        #!/usr/bin/env sh
        set -e
        export SSL_CERT_FILE=/tmp/tuf-ca.crt
        export CURL_CA_BUNDLE=/tmp/tuf-ca.crt

        cosign verify \
            --certificate-identity="${CERT_IDENTITY}" \
            --certificate-oidc-issuer="${CERT_ISSUER}" \
            "${IMAGE_REF}"
```

Generate a Tekton Task for attestation (TUF mode):

```yaml
# REVIEW BEFORE RUNNING
apiVersion: tekton.dev/v1
kind: Task
metadata:
  name: tas-attest
spec:
  params:
    - name: image-ref
      type: string
      description: Fully qualified image reference to attest
    - name: sbom-path
      type: string
      description: Path to the SBOM file
      default: /workspace/sbom.json
  volumes:
    - name: oidc-token
      projected:
        sources:
          - serviceAccountToken:
              audience: trusted-artifact-signer
              expirationSeconds: 3600
              path: oidc-token
  steps:
    - name: attest-image
      image: registry.redhat.io/rhtas/cosign-rhel9:latest
      env:
        - name: IMAGE_REF
          value: $(params.image-ref)
        - name: SBOM_PATH
          value: $(params.sbom-path)
      volumeMounts:
        - name: oidc-token
          mountPath: /var/run/sigstore/cosign
          readOnly: true
      script: |
        #!/usr/bin/env sh
        set -e
        export SSL_CERT_FILE=/tmp/tuf-ca.crt
        export CURL_CA_BUNDLE=/tmp/tuf-ca.crt
        export COSIGN_YES=true
        export COSIGN_OIDC_CLIENT_ID=trusted-artifact-signer
        export SIGSTORE_ID_TOKEN=$(cat /var/run/sigstore/cosign/oidc-token)

        cosign attest \
            --predicate="${SBOM_PATH}" \
            --type=spdxjson \
            "${IMAGE_REF}"
```

---

**Explicit URL Mode Snippets (when TUF not available or user requests it):**

If TUF is not available or user explicitly requests `--use-signing-config=false`,
generate these snippets instead (explicit URL flags with
`--use-signing-config=false`).

**Signing task (Explicit URL mode):**

```yaml
# REVIEW BEFORE RUNNING
apiVersion: tekton.dev/v1
kind: Task
metadata:
  name: tas-sign-explicit
spec:
  params:
    - name: image-ref
      type: string
    - name: fulcio-url
      type: string
    - name: rekor-url
      type: string
    - name: oidc-issuer
      type: string
    - name: oidc-client-id
      type: string
      default: trusted-artifact-signer
  volumes:
    - name: oidc-token
      projected:
        sources:
          - serviceAccountToken:
              audience: trusted-artifact-signer
              expirationSeconds: 3600
              path: oidc-token
  steps:
    - name: sign-image
      image: registry.redhat.io/rhtas/cosign-rhel9:latest
      env:
        - name: IMAGE_REF
          value: $(params.image-ref)
        - name: FULCIO_URL
          value: $(params.fulcio-url)
        - name: REKOR_URL
          value: $(params.rekor-url)
        - name: OIDC_ISSUER
          value: $(params.oidc-issuer)
        - name: OIDC_CLIENT_ID
          value: $(params.oidc-client-id)
      volumeMounts:
        - name: oidc-token
          mountPath: /var/run/sigstore/cosign
          readOnly: true
      script: |
        #!/usr/bin/env sh
        set -e

        # Extract TAS server CA certificate
        TAS_HOST=$(echo "${FULCIO_URL}" | sed 's|^https://||' | cut -d/ -f1)
        echo | openssl s_client -showcerts -connect "${TAS_HOST}:443" 2>/dev/null \
            | sed -n '/BEGIN CERTIFICATE/,/END CERTIFICATE/p' > /tmp/tas-ca.crt
        export SSL_CERT_FILE=/tmp/tas-ca.crt
        export CURL_CA_BUNDLE=/tmp/tas-ca.crt

        IDENTITY_TOKEN=$(cat /var/run/sigstore/cosign/oidc-token)

        cosign sign \
            --use-signing-config=false \
            --fulcio-url="${FULCIO_URL}" \
            --rekor-url="${REKOR_URL}" \
            --oidc-issuer="${OIDC_ISSUER}" \
            --oidc-client-id="${OIDC_CLIENT_ID}" \
            --identity-token="${IDENTITY_TOKEN}" \
            --yes \
            "${IMAGE_REF}"
```

**Verification task (Explicit URL mode):**

```yaml
# REVIEW BEFORE RUNNING
apiVersion: tekton.dev/v1
kind: Task
metadata:
  name: tas-verify-explicit
spec:
  params:
    - name: image-ref
      type: string
    - name: rekor-url
      type: string
    - name: certificate-identity
      type: string
    - name: certificate-oidc-issuer
      type: string
  steps:
    - name: verify-image
      image: registry.redhat.io/rhtas/cosign-rhel9:latest
      env:
        - name: IMAGE_REF
          value: $(params.image-ref)
        - name: REKOR_URL
          value: $(params.rekor-url)
        - name: CERT_IDENTITY
          value: $(params.certificate-identity)
        - name: CERT_ISSUER
          value: $(params.certificate-oidc-issuer)
      script: |
        #!/usr/bin/env sh
        set -e

        TAS_HOST=$(echo "${REKOR_URL}" | sed 's|^https://||' | cut -d/ -f1)
        echo | openssl s_client -showcerts -connect "${TAS_HOST}:443" 2>/dev/null \
            | sed -n '/BEGIN CERTIFICATE/,/END CERTIFICATE/p' > /tmp/tas-ca.crt
        export SSL_CERT_FILE=/tmp/tas-ca.crt
        export CURL_CA_BUNDLE=/tmp/tas-ca.crt

        cosign verify \
            --use-signing-config=false \
            --rekor-url="${REKOR_URL}" \
            --certificate-identity="${CERT_IDENTITY}" \
            --certificate-oidc-issuer="${CERT_ISSUER}" \
            "${IMAGE_REF}"
```

**Attestation task (Explicit URL mode):**

```yaml
# REVIEW BEFORE RUNNING
apiVersion: tekton.dev/v1
kind: Task
metadata:
  name: tas-attest-explicit
spec:
  params:
    - name: image-ref
      type: string
    - name: fulcio-url
      type: string
    - name: rekor-url
      type: string
    - name: oidc-issuer
      type: string
    - name: oidc-client-id
      type: string
      default: trusted-artifact-signer
    - name: sbom-path
      type: string
      default: /workspace/sbom.json
  volumes:
    - name: oidc-token
      projected:
        sources:
          - serviceAccountToken:
              audience: trusted-artifact-signer
              expirationSeconds: 3600
              path: oidc-token
  steps:
    - name: attest-image
      image: registry.redhat.io/rhtas/cosign-rhel9:latest
      env:
        - name: IMAGE_REF
          value: $(params.image-ref)
        - name: FULCIO_URL
          value: $(params.fulcio-url)
        - name: REKOR_URL
          value: $(params.rekor-url)
        - name: OIDC_ISSUER
          value: $(params.oidc-issuer)
        - name: OIDC_CLIENT_ID
          value: $(params.oidc-client-id)
        - name: SBOM_PATH
          value: $(params.sbom-path)
      volumeMounts:
        - name: oidc-token
          mountPath: /var/run/sigstore/cosign
          readOnly: true
      script: |
        #!/usr/bin/env sh
        set -e

        TAS_HOST=$(echo "${FULCIO_URL}" | sed 's|^https://||' | cut -d/ -f1)
        echo | openssl s_client -showcerts -connect "${TAS_HOST}:443" 2>/dev/null \
            | sed -n '/BEGIN CERTIFICATE/,/END CERTIFICATE/p' > /tmp/tas-ca.crt
        export SSL_CERT_FILE=/tmp/tas-ca.crt
        export CURL_CA_BUNDLE=/tmp/tas-ca.crt

        IDENTITY_TOKEN=$(cat /var/run/sigstore/cosign/oidc-token)

        cosign attest \
            --use-signing-config=false \
            --fulcio-url="${FULCIO_URL}" \
            --rekor-url="${REKOR_URL}" \
            --oidc-issuer="${OIDC_ISSUER}" \
            --oidc-client-id="${OIDC_CLIENT_ID}" \
            --identity-token="${IDENTITY_TOKEN}" \
            --predicate="${SBOM_PATH}" \
            --type=spdxjson \
            --yes \
            "${IMAGE_REF}"
```

---

**Keycloak Token Acquisition in Tekton (when K8s OIDC is not configured):**

When the cluster's OIDC issuer is not registered in Fulcio and a Keycloak/RHBK
provider is used instead, add a token acquisition step before signing:

```yaml
# REVIEW BEFORE RUNNING
steps:
  - name: get-oidc-token
    image: registry.access.redhat.com/ubi9/ubi-minimal:latest
    env:
      - name: OIDC_ISSUER
        value: $(params.oidc-issuer)
      - name: OIDC_CLIENT_ID
        value: $(params.oidc-client-id)
    script: |
      #!/usr/bin/env sh
      set -e
      # For confidential clients:
      IDENTITY_TOKEN=$(curl -s -X POST \
          "${OIDC_ISSUER}/protocol/openid-connect/token" \
          -d "grant_type=client_credentials" \
          -d "client_id=${OIDC_CLIENT_ID}" \
          -d "client_secret=${OIDC_CLIENT_SECRET}" \
          | jq -r '.access_token')
      echo -n "$IDENTITY_TOKEN" > /workspace/identity-token
```

---

Substitute detected endpoint URLs for variable/parameter references when
known. Keep parameter references when endpoints are not detected so the user
can configure them manually.

#### 8c — Gaps Data

Include the evaluated gap results from Step 6 as the `gaps` array.

#### 8d — Endpoints Data

Include the discovered endpoints from Step 5 as the `endpoints` object.

## Tekton vs Jenkins/GitLab OIDC

Tekton Pipelines run natively on Kubernetes, which provides a fundamentally
different OIDC model compared to Jenkins and GitLab CI:

| Aspect | Tekton | Jenkins | GitLab CI |
|--------|--------|---------|-----------|
| Token source | Projected `serviceAccountToken` volume or Tekton Chains | External Keycloak `curl` call | Native `id_tokens` keyword |
| Configuration | Volume projection with `audience` parameter | Keycloak URL, realm, client ID, secret | `id_tokens: SIGSTORE_ID_TOKEN: aud:` |
| Credentials needed | None (K8s-managed) or Keycloak credentials | Keycloak service account credentials | None (GitLab-managed) |
| Fulcio issuer type | `kubernetes` (SA token) or `email` (Keycloak) | `email` (via Keycloak) | `gitlab-pipeline` |
| Token variable | Mounted file at projected volume path | `IDENTITY_TOKEN` (manually fetched) | `SIGSTORE_ID_TOKEN` (auto-populated) |
| Automatic signing | Tekton Chains (optional) | Not available | Not available |

## Examples

### Basic Scan (YAML Files)

Scan Tekton Pipeline YAML files from a directory:

```
/tas-integrator:scan-tekton

Pipeline source: ./pipelines/
Namespace: trusted-artifact-signer
```

### Cluster Scan

Scan live Tekton resources from a cluster namespace:

```
/tas-integrator:scan-tekton

Pipeline source: cluster
Tekton namespace: ci-pipelines
TAS namespace: trusted-artifact-signer
```

### Scan with Explicit Endpoints and YAML Save

Override endpoint URLs and write the blueprint as YAML:

```
/tas-integrator:scan-tekton --output=save --format=yaml

Pipeline source: ./tekton-pipeline.yaml
Rekor URL: https://rekor.tas.example.com
Fulcio URL: https://fulcio.tas.example.com
TUF URL: https://tuf.tas.example.com
```

### Scan with Display and Save

Display the blueprint and save it to a custom output path:

```
/tas-integrator:scan-tekton --output=both --output_path=./reports/tekton-scan.md

Pipeline source: cluster
Tekton namespace: build-pipelines
TAS namespace: trusted-artifact-signer
```
