# Tekton OIDC and signing reference

## Signing mode

Apply the shared [RHTAS Cosign mode reference](../../../shared/knowledge-base/redhat-cosign-tuf-patterns.md)
for mode detection and the TUF versus explicit-URL recommendation. Preserve a
valid existing mode, and treat explicit service URLs as valid when the command
uses `--use-signing-config=false`.

## Kubernetes service account token OIDC

Tekton Pipelines run as Kubernetes pods. The primary OIDC mechanism is
Kubernetes service account token projection, where the cluster's OIDC issuer
provides short-lived identity tokens to pods via projected volumes.

### Projected volume token pattern

Detect `serviceAccountToken` projected volumes with an `audience` parameter
in PipelineRun, TaskRun, or Task specs:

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

The token is then mounted and read by signing steps:

```yaml
steps:
  - name: sign
    volumeMounts:
      - name: oidc-token
        mountPath: /var/run/sigstore/cosign
    script: |
      IDENTITY_TOKEN=$(cat /var/run/sigstore/cosign/oidc-token)
      cosign sign --identity-token="$IDENTITY_TOKEN" "$IMAGE"
```

### Fulcio issuer type

When using Kubernetes service account tokens, the Fulcio OIDC issuer should
be configured with type `kubernetes`. The issuer URL is the cluster's OIDC
issuer URL (from `kubectl get --raw /.well-known/openid-configuration`).

For Keycloak-based OIDC in Tekton, the issuer type is `email` (same as
Jenkins Keycloak integration).

## Tekton Chains

Tekton Chains is an optional controller that automatically signs TaskRun
results using the cluster's signing infrastructure. Detect Chains by checking
for the `chains.tekton.dev` namespace annotations or the Chains controller
deployment. When Chains is present, signing may be automatic without explicit
`cosign sign` steps in the pipeline.

## SPIFFE/SPIRE workload identity

On OpenShift with SPIRE configured, Tekton tasks may obtain SPIFFE-based
identity tokens. Detect SPIRE agent socket mounts and
`/run/spire/sockets/agent.sock` volume paths.

## Provider findings

For Keycloak, Kubernetes OIDC, SPIFFE/SPIRE, or a generic issuer, compare
discovery URL, issuer, audience, claims, TLS trust, and token lifetime with
Fulcio. Explain when the provider's token requires specific cluster
configuration. Refer to the shared OIDC knowledge base for issuer and claim
details.

| Provider | Tekton implication |
|---|---|
| Kubernetes OIDC | Native to Tekton pods; use projected `serviceAccountToken` volume with audience matching Fulcio client ID. Requires cluster OIDC issuer registered in Fulcio. |
| Keycloak / RHBK | Fetch token via `curl` in a task step; suitable when cluster OIDC issuer is not registered in Fulcio. |
| SPIFFE / SPIRE | Use SPIFFE workload identity from agent socket; requires SPIRE integration on the cluster. |
| Tekton Chains | Automatic signing; no explicit token acquisition needed in pipeline steps. |
| GitHub Actions | Not applicable for Tekton pipelines running on Kubernetes. |
| GitLab native OIDC | Not applicable for Tekton pipelines running on Kubernetes. |
| Generic OIDC | Record discovery URL, grant type, audience, token storage, and claim mapping; request provider documentation when unknown. |

For all providers, compare issuer and client ID with Fulcio configuration,
check TLS trust, and flag long-lived tokens or secrets embedded in task
scripts.
