<!-- markdownlint-disable -->

# Hardening Report: piiiico--proof-of-commitment/v0.5.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **piiiico--proof-of-commitment/v0.5.2** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): action.yml step 'Audit dependencies' puts a GitHub Actions expression straight into the run: command: `run: ${{ github.action_path }}/scripts/audit.sh`. The expression is substituted into the script text before bash parses it, so the path is never quoted. Fix: read it from the runner-provided env var and quote it, e.g. `run: "$GITHUB_ACTION_PATH/scripts/audit.sh"`.

Locations:

- `action.yml:69`

### script-injection (severity: high)

scripts/audit.sh (the entrypoint the composite run: step calls) pastes the shell variable $PKG into Python source code: `SINGLE_PAYLOAD="{\"packages\": [$(python3 -c "import json; print(json.dumps('$PKG'))")]}"`. $PKG is a package name taken from inputs.packages or from the repo's package.json/requirements.txt, so it is workflow-controlled. A name containing a single quote can break out of the Python string literal and run arbitrary Python. Fix: pass it as an argument instead, e.g. `python3 -c 'import json,sys; print(json.dumps(sys.argv[1]))' "$PKG"`.

Locations:

- `scripts/audit.sh:165`

### github-env-injection (severity: high)

Case (f), multi-line write with a fixed heredoc delimiter: scripts/audit.sh (run by the composite step) writes `audit-summary<<AUDIT_SUMMARY_EOF`, then `summary`, then `AUDIT_SUMMARY_EOF` to $GITHUB_OUTPUT. `summary` contains package names, which come from inputs.packages or the repo's package files, plus data returned by the API. A value containing a line equal to `AUDIT_SUMMARY_EOF` ends the block early and can inject more outputs (e.g. overwrite has-critical/critical-count). Fix: generate the delimiter from a secure random source on every run (e.g. secrets.token_hex / uuid4 in Python) and check that it does not appear in the summary.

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

action.yml: the step now runs '"$GITHUB_ACTION_PATH/scripts/audit.sh"' (quoted env var) instead of the inline ${{ github.action_path }} expression. This is the same change as the previous harden. scripts/audit.sh: $PKG is now passed to python as sys.argv[1] instead of being pasted into Python source. The audit-summary output now uses a random delimiter from secrets.token_hex(16) each run, regenerated if it appears in the summary, with a newline added before the closing delimiter if needed. I also changed the '$PACKAGES_FILE' paths that were pasted into Python code to be passed via sys.argv.

