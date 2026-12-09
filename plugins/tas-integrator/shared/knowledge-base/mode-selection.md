# Mode Selection: TUF Mode vs Explicit URL Mode

Shared mode selection logic used by all scan skills. Platform-specific
snippets (Jenkinsfile, GitLab CI YAML, Tekton Task YAML) are documented in
each skill's `detailed-scan-reference.md`.

---

## Priority Order

Choose which mode to generate based on existing configuration, TUF
availability, and user preference.

| Priority | Condition | Mode | Reason |
|----------|-----------|------|--------|
| 1 | User explicitly asks for `--use-signing-config=false` or "explicit URLs" | **Explicit URL Mode** | Honor user override request |
| 2 | Existing pipelines use TUF mode (`cosign initialize` detected) | **TUF Mode** | Preserve current configuration |
| 3 | Existing pipelines use Explicit URL mode (`--use-signing-config=false` detected) | **Explicit URL Mode** | Preserve current configuration |
| 4 | No existing integration + TUF endpoint detected | **TUF Mode (Recommended)** | Greenfield — use best practice |
| 5 | No existing integration + TUF NOT detected | **Explicit URL Mode** | TUF unavailable, fallback required |

Platform-specific modes (e.g., Tekton Chains automatic signing) may insert
additional priorities between rows 3 and 4.

---

## Decision Logic

1. Check if user explicitly requested explicit URL mode in their query (see
   detection patterns below).
   - If yes → **Use Explicit URL Mode** (override everything)
2. Check `current_mode` from pipeline scanning:
   - If `TUF` → **Use TUF Mode** (preserve existing)
   - If `Explicit URLs` → **Use Explicit URL Mode** (preserve existing)
   - If `Unknown` or `None` → Continue to step 3
3. Check if `tuf_url` was discovered during endpoint detection:
   - If yes → **Use TUF Mode** (greenfield recommendation)
   - If no → **Use Explicit URL Mode** (fallback)

---

## User Query Detection

Look for these phrases to detect explicit URL mode override:
- "use explicit URLs"
- "without TUF"
- "--use-signing-config=false"
- "don't use TUF"
- "explicit service URLs"
- "disable signing config"

---

## Mode Recommendation Output

Use the shared [signing-mode blueprint section](signing-mode-blueprint.md)
for the mode comparison, placeholders, and recommendation wording. Set
`{{ci_platform}}` to the platform name (e.g., `Jenkins`, `GitLab runners`,
`Tekton Pipelines`) and retain the platform-specific pipeline snippets from
each skill's `detailed-scan-reference.md`.
