# code-alignment — purrdf v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/purrdf`
- Branch at generation: main
- HEAD: 0ed3d09e7aff273e86dcbaf9a6187ccb7647111e
- Tracked files: 20287
- Tracked docs markdown: 178

## Build manifests (tracked at the commit above)
- `Cargo.toml`
- `Makefile`
- `CLAUDE.md`
- `AGENTS.md`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 27
- `.cargo`: 1
- `.claude`: 8
- `.githooks`: 2
- `.github`: 20
- `LICENSES`: 13
- `bindings`: 391
- `corpora`: 176
- `crates`: 12258
- `docs`: 529
- `examples`: 3
- `generated`: 57
- `queries`: 92
- `scripts`: 160
- `vectors`: 6550

## Prior doc waves
- `docs/jira/v26.10.26`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/purrdf
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
