# sb-pack-intake-clipper

Rules and a template for saving an original clip or note under `raw/<domain>/` without cloud processing or automatic text extraction.

`extraction: none` means the pack only helps file source material. It does not download pages, transcribe audio, or transform content automatically.

## What gets installed

- `plugins/intakes/sb-intake-clipper/` — plugin manifest, permissions, and intake rules;
- `templates/clipper/raw-note.md` — source note template with source and original content fields.

## Installation

From the official SBP registry:

```bash
sb install alrevion/sb-pack-intake-clipper /path/to/vault
sb check /path/to/vault
sb doctor /path/to/vault
```

You can also install a local directory instead of the registry:

```bash
sb install /path/to/sb-pack-intake-clipper /path/to/vault
```

A release archive is also supported through `sb install <url-to-tar.gz> /path/to/vault --sha256 <hash>`.

## Usage

1. Save the original clip or note under `raw/<domain>/`, using `raw-note.md` as the template.
2. Then ask an agent to prepare `seed`/`observed` drafts in `staging/` for manual review.
3. Never include passwords, tokens, keys, credentials, or personal data in the pack.

Detailed rules and template fields: `plugins/**/USAGE.md`.

## Important

- Save the original unchanged under `raw/<domain>/` first.
- Cloud extraction is prohibited; local processing is allowed only after saving the original and with owner approval.
- Put `seed` and `observed` drafts in `staging/` for review.
- Never create `verified` atoms from this intake.

## License

PolyForm Noncommercial License 1.0.0. Required Notice: Copyright (c) 2026 Alrevion
(https://alrevion.com). Commercial licensing: see `COMMERCIAL-LICENSE.md`
(`team@alrevion.com`).
