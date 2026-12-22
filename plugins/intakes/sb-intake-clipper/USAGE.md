# sb-intake-clipper

Rules and a template for saving an original clip or note under `raw/<domain>/` without cloud processing or automatic text extraction.

## Rules

- Save the original unchanged under `raw/<domain>/` first.
- Cloud extraction is prohibited; local processing is allowed only after saving the original and with owner approval.
- Put `seed` and `observed` drafts in `staging/` for review.
- Never create `verified` atoms from this intake.

## Files

- `plugins/intakes/sb-intake-clipper/` — plugin manifest, permissions, and intake rules;
- `templates/clipper/raw-note.md` — source note template with source and original content fields.

This is a declarative pack with no executable code. Users or agents apply the templates and rules; there are no automatic writes to `memory/`.
