# Repository proposals

Submit `contributions/repositories/<id>.json` through a PR using the [schema](../repository-schema.json); `id` must match the filename, `kind` is `void-repodata` (an XBPS index URL) or `void-templates` (a template archive URL), and all example values below must be replaced.
Validation checks the proposal without fetching its URLs; merging does not enable the repository, which requires separate maintainer review and configuration.

```json
{
  "version": 1,
  "id": "example-repo",
  "name": "Example repository",
  "kind": "void-repodata",
  "url": "https://example.org/void/x86_64-repodata",
  "reason": "Provides maintained Void-compatible packages absent from existing sources.",
  "evidence": ["https://example.org/void/about"]
}
```
