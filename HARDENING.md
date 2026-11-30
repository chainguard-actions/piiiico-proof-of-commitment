<!-- markdownlint-disable -->

# Hardening Report: piiiico--proof-of-commitment/v0.5.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **piiiico--proof-of-commitment/v0.5.1** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): a GitHub Actions expression is put straight into the composite step's run: command: `run: ${{ github.action_path }}/scripts/audit.sh`. The value is pasted into the script text before the shell reads it. Fix: use the runner env var with quotes, e.g. `run: "$GITHUB_ACTION_PATH/scripts/audit.sh"`.

Locations:

- `action.yml:68`

### github-env-injection (severity: high)

Rule (f): a multi-line value goes to $GITHUB_OUTPUT between fixed heredoc delimiters. The script audit.sh, which the 'Audit dependencies' step runs, writes `audit-summary<<AUDIT_SUMMARY_EOF`, then `summary`, then `AUDIT_SUMMARY_EOF`. `summary` contains package names, which come from inputs.packages or the workspace package.json/requirements.txt, plus fields from the API response (inputs.api-url sets which server). If any of these values contains a line equal to AUDIT_SUMMARY_EOF, the block ends early and every later line becomes a new output entry. Fix: build the delimiter from a secure random source on every run (e.g. secrets.token_hex / /dev/urandom).

Locations:

- `scripts/audit.sh:337`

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

action.yml: replaced the inline ${{ github.action_path }} in run: with the quoted runner env var "$GITHUB_ACTION_PATH/scripts/audit.sh" (re-applying the prior harden). scripts/audit.sh: the embedded Python now writes audit-summary to GITHUB_OUTPUT with a per-run random heredoc delimiter (AUDIT_SUMMARY_EOF_ + os.urandom(16).hex()) instead of the fixed AUDIT_SUMMARY_EOF; multi-line summary content kept unchanged.

