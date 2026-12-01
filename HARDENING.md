<!-- markdownlint-disable -->

# Hardening Report: modeled-information-format--structured-madr/v1.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **modeled-information-format--structured-madr/v1.2.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite step in action.yml uses a version tag instead of a full 40-character commit SHA: 'uses: actions/setup-node@v6'. Tags can be moved, so whoever controls the tag can change the code this action runs. Pin it to a commit SHA.

Locations:

- `action.yml:53`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 5ce1dc5..7f76fab 100644
--- a/action.yml
+++ b/action.yml
@@ -48,8 +48,25 @@ outputs:
 runs:
   using: 'composite'
   steps:
     - name: Setup Node.js
-      uses: actions/setup-node@v6
+      uses: actions/setup-node@249970729cb0ef3589644e2896645e5dc5ba9c38 # v6
       with:
         node-version: '20'
 

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned actions/setup-node@v6 to 249970729cb0ef3589644e2896645e5dc5ba9c38 (# v6), re-applying the prior harden patch. Other steps already use env vars for inputs.

