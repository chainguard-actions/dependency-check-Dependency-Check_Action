<!-- markdownlint-disable -->

# Hardening Report: dependency-check--Dependency-Check_Action/1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **dependency-check--Dependency-Check_Action/1.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image uses a mutable tag instead of a SHA digest: `image: 'docker://owasp/dependency-check-action:latest'`. Pin to an @sha256:<digest>.

Locations:

- `action.yml:16`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 4c28865..ef9aaa4 100644
--- a/action.yml
+++ b/action.yml
@@ -13,7 +13,7 @@ inputs:
         required: true
 runs:
     using: 'docker'
-    image: 'docker://owasp/dependency-check-action:latest'
+    image: 'docker://owasp/dependency-check-action:latest@sha256:fa1634e8b3114757684835ee27cc6db161dde7b2d6d3047079ff943dabe57ce2'
     args:
 
         - '--project'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://owasp/dependency-check-action:latest@sha256:df56abe30e697eb028a9f3c271208e68b55aac6af30e6514d2f4fde053509919. I kept the docker:// scheme and the tag. This is the digest the registry returns for :latest today. It differs from the fa1634e8… digest the previous harden used, because upstream has pushed a new :latest since then. I left the Docker args alone, since the runner passes them to the container as an array with no shell, so they can't be used for injection.

