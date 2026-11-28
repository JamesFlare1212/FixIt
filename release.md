+++
title = 'Release pipeline'
+++

## Delivery flow

```mermaid
flowchart LR
  A[Commit] --> B[Build]
  B --> C{Tests pass?}
  C -->|Yes| D[Publish]
  C -->|No| E[Revise]
```

## Release checklist

Before publishing, verify the build and review the release notes. The handoff diagram below records ownership of the final steps.

1. **Confirm scope** — Record the result in the release notes before proceeding.

2. **Review dependencies** — Record the result in the release notes before proceeding.

3. **Run unit tests** — Record the result in the release notes before proceeding.

4. **Build artifacts** — Record the result in the release notes before proceeding.

5. **Check examples** — Record the result in the release notes before proceeding.

6. **Validate signatures** — Record the result in the release notes before proceeding.

7. **Review accessibility** — Record the result in the release notes before proceeding.

8. **Check translations** — Record the result in the release notes before proceeding.

9. **Prepare release notes** — Record the result in the release notes before proceeding.

10. **Review tags** — Record the result in the release notes before proceeding.

11. **Archive artifacts** — Record the result in the release notes before proceeding.

12. **Approve promotion** — Record the result in the release notes before proceeding.

13. **Confirm scope** — Record the result in the release notes before proceeding.

14. **Review dependencies** — Record the result in the release notes before proceeding.

15. **Run unit tests** — Record the result in the release notes before proceeding.

16. **Build artifacts** — Record the result in the release notes before proceeding.

17. **Check examples** — Record the result in the release notes before proceeding.

18. **Validate signatures** — Record the result in the release notes before proceeding.

19. **Review accessibility** — Record the result in the release notes before proceeding.

20. **Check translations** — Record the result in the release notes before proceeding.

21. **Prepare release notes** — Record the result in the release notes before proceeding.

22. **Review tags** — Record the result in the release notes before proceeding.

23. **Archive artifacts** — Record the result in the release notes before proceeding.

24. **Approve promotion** — Record the result in the release notes before proceeding.

## Deployment handoff

```mermaid
sequenceDiagram
  participant CI as Build runner
  participant QA as Reviewer
  participant CDN as Registry
  CI->>QA: Request approval
  QA-->>CI: Approve release
  CI->>CDN: Publish package
```
