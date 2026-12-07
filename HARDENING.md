<!-- markdownlint-disable -->

# Hardening Report: dependency-check--Dependency-Check_Action/1.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **dependency-check--Dependency-Check_Action/1.1.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

This Docker action's runs.image uses a mutable tag instead of a SHA digest: `image: 'docker://owasp/dependency-check-action:latest'`. Whoever controls the image tag can change what code runs. Pin it to a digest, e.g. `docker://owasp/dependency-check-action@sha256:<digest> # latest`.

Locations:

- `action.yml:18`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 3ec9760..228e680 100644
--- a/action.yml
+++ b/action.yml
@@ -15,7 +15,7 @@ inputs:
         required: false
 runs:
     using: 'docker'
-    image: 'docker://owasp/dependency-check-action:latest'
+    image: 'docker://owasp/dependency-check-action:latest@sha256:0baed58d5d34257d13f04cda00b3928a6f1db238fe6014723d80e5725b2d059d'
     args:
 
         - '--project'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://owasp/dependency-check-action:latest@sha256:df56abe30e697eb028a9f3c271208e68b55aac6af30e6514d2f4fde053509919. I kept the docker:// scheme and the tag. The digest came from a registry lookup today, so it differs from the previous harden's 0baed58... pin. That's expected, since 'latest' has been updated since then. I didn't change the Docker args: the runner passes them straight to the container without a shell, so they can't be used for injection.

