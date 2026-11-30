<!-- markdownlint-disable -->

# Hardening Report: piiiico--proof-of-commitment/v0.5.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **piiiico--proof-of-commitment/v0.5.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) violation: action.yml has a GitHub Actions expression placed directly in a run: block: `run: ${{ github.action_path }}/scripts/audit.sh`. The runner substitutes the expression into the script text before bash parses it, and the scan treats any `${{ }}` inside run: as a finding. Fix: use the runner-provided env var instead, e.g. `run: "$GITHUB_ACTION_PATH/scripts/audit.sh"`.

Locations:

- `action.yml:68`

### github-env-injection (severity: high)

Case (f), multi-line write with a fixed heredoc delimiter: the audit step (scripts/audit.sh, called from action.yml step 'audit') writes `audit-summary<<AUDIT_SUMMARY_EOF`, then the summary, then `AUDIT_SUMMARY_EOF` to $GITHUB_OUTPUT. The summary includes package names, risk flags and error strings. These come from inputs.packages, the repo's package.json/requirements.txt, or the response from the API at the user-set inputs.api-url. A value with a line equal to AUDIT_SUMMARY_EOF ends the block early, and every line after it becomes a new output. Fix: build the delimiter from a secure random source on every run (e.g. secrets.token_hex / uuid4 in the Python block).

Locations:

- `scripts/audit.sh:318`
- `action.yml:66`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 41fe4aa..9f6d456 100644
--- a/action.yml
+++ b/action.yml
@@ -62,10 +62,27 @@ outputs:
 runs:
   using: 'composite'
   steps:
     - name: Audit dependencies
       id: audit
       shell: bash
-      run: ${{ github.action_path }}/scripts/audit.sh
+      run: '"$GITHUB_ACTION_PATH/scripts/audit.sh"'
       env:
         INPUT_PACKAGES: ${{ inputs.packages }}
         INPUT_PACKAGES_FILE: ${{ inputs.packages-file }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, prior-fix

**Notes:**

action.yml: replaced the inline ${{ github.action_path }} with the quoted "$GITHUB_ACTION_PATH/scripts/audit.sh". This re-applies the previous harden's change. scripts/audit.sh: the audit-summary heredoc delimiter written to $GITHUB_OUTPUT is now different on every run (AUDIT_SUMMARY_EOF_ plus secrets.token_hex(16)). The Python block also adds a trailing newline before the delimiter if the summary lacks one. The Python is fed through a quoted heredoc ('PYEOF'), so the shell doesn't change its quoting.

