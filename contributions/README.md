# Package contributions

To propose a new package repository, use the [repository proposal format](repositories/README.md) in a separate PR.

Add one JSON file per exact package name under `packages/`. Read
[CONTRIBUTING.md](../CONTRIBUTING.md) and choose classifications from
[taxonomy.json](../taxonomy.json). These are illustrative examples, not entries
to copy into the catalog without checking the package and evidence.

## Existing repository package

`packages/example-browser.json`:

```json
{
  "version": 1,
  "package": "example-browser",
  "kind": "override",
  "cat": "network",
  "sub": "browsers",
  "reason": "Upstream describes this package as a web browser.",
  "evidence": ["https://example.org/browser"]
}
```

## Package outside configured repositories

`packages/example-tool.json`:

```json
{
  "version": 1,
  "package": "example-tool",
  "kind": "extra",
  "cat": "system",
  "sub": "administration",
  "reason": "Upstream provides a system administration tool not in the configured repositories.",
  "evidence": ["https://example.org/tool"]
}
```

Evidence must contain at least one HTTPS URL for `extra`. It is optional but
recommended for `override`. Links are not executed or fetched by the validator.

Do not classify an inheriting subpackage separately. For example, when
`example-devel` inherits from `example`, propose the correction to `example`.
Suffixes alone do not prove inheritance: authoritative checks use repository
metadata and the private resolver.

## Local format check

Install the external validator in a virtual environment:

```sh
python3 -m venv .validator
.validator/bin/pip install "check-jsonschema==0.40.0" "rfc3986-validator==0.1.1"
jq -e -s 'length == 1' contributions/packages/example-tool.json
.validator/bin/check-jsonschema --force-filetype yaml \
  --schemafile contributions/schema.json contributions/packages/example-tool.json
```

The JSON syntax check comes first; the safe YAML loader then detects duplicate
JSON keys as well as schema violations. Do not commit the environment or any
Python files. Local schema validation does not check exact filename identity,
inventory, maintainers' assignments or acceptance. Public CI and private review
perform those checks.

If an accepted `extra` later appears in a configured repository, propose its
migration to `override` with evidence. Request retractions through the maintainer;
ordinary contribution PRs do not delete files.
