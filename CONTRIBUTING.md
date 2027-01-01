# Contributing

Package and repository proposals require maintainer approval before publication; passing validation does not imply acceptance.

KVoidCat uses one main category, an optional subcategory and optional tags per base package. Consult [taxonomy.json](taxonomy.json) and the [contribution schema](contributions/schema.json).

## Submit a correction

1. Open a package in the [catalogue](https://kvoidcat.khame.dev/), choose **Suggest a correction**, fill in the category and reason, then continue on GitHub.
2. GitHub prepares `contributions/packages/<package>.json`; sign in, commit to your fork and open a pull request, keeping unrelated changes out.
3. Choose `override` for an existing repository package or `extra` for a package outside the configured repositories. For a subpackage that inherits a category, propose a correction to its base package instead.
4. Explain the classification and provide reliable upstream or packaging evidence where possible.
5. Open a pull request. The maintainer reviews the proposal. Do not expect immediate publication.

Example (illustrative only; do not submit this placeholder):

```json
{
  "version": 1,
  "package": "example-package",
  "kind": "override",
  "cat": "network",
  "sub": "browsers",
  "tags": [
    "toolkit:qt"
  ],
  "reason": "The upstream documentation describes a web browser.",
  "evidence": [
    "https://example.org/"
  ]
}
```

Fields: `version` must be 1; `package` must match the filename exactly; `kind` is override or extra; `cat`, optional `sub` and optional `tags` use the published taxonomy; `reason` is required; `evidence` is a list of HTTPS URLs, required and nonempty for `extra` and optional for `override`. Omit unused optional fields.

Do not submit secrets, personal information, executable code, changes to taxonomy/schema/workflows or fabricated evidence. To retract an accepted contribution or propose changes to the taxonomy, contact the maintainer instead of deleting a contribution file.

## Propose a repository

Open a PR adding `contributions/repositories/<id>.json` with its name, type, HTTPS source URL, reason and evidence, following the [repository proposal example](contributions/repositories/README.md).
Merging records the proposal; the maintainer must separately review and enable the source before its packages enter the catalogue.

## Validation and publication

Public CI checks the file format, allowed paths and taxonomy using the base branch schema. The released catalog is only a preliminary inventory reference; unavailable or uncertain package membership is inconclusive, not proof of acceptance. The private development repository performs authoritative repository, identity, conflict and classification checks before publication. Maintainer overrides take precedence. No PR is automatically merged or published.

Contributions to the catalog data are submitted under [LICENSE-DATA](LICENSE-DATA). Only submit information you have the right to contribute.

See [contributions/README.md](contributions/README.md) for override/extra examples and a local external-validator command. Issues can also request a separate review of taxonomy, rules or mappings; ordinary package PRs cannot change these.
