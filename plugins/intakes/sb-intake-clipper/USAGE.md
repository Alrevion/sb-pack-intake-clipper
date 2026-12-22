# sb-intake-clipper

Declarative, raw-first intake for clipped pages and notes. No cloud extraction and no
executable code in this pack.

- File the original clip unchanged under `raw/<domain>/` first.
- `extraction: none` means dumb filing only; no automatic content transformation.
- Any later local extraction must happen only after the raw copy and owner approval.
- Stage seeds/observed atoms in `staging/` for review; never emit `verified`.
- Do not include passwords, API keys, tokens, private keys, credentials, or personal data.
