# h-sigma/hermes-lcm fork

`main` mirrors `upstream/main`. `sigma` (default) = the Hermes catalog RC2 package (`upstream/catalog-rc2-packaging`, what `hermes plugins install hermes-lcm` ships) + the patches below. Install from `sigma`.
Install: `hermes plugins install h-sigma/hermes-lcm --ref <40-char sha of sigma> --force --enable`

## Carried patches (drop each once it lands upstream)

| Patch | Upstream | Why |
|---|---|---|
| `summary_target_ratio` on `LCMEngine` | stephenschoettler/hermes-lcm#731 | Hermes `compression.idle_compact_after_seconds` reads it unguarded; without it every idle gate raises `AttributeError` on an LCM profile. |
| `messages_fts` indexes tool-call names + arguments (`message_tool_search` sidecar + `messages_search` view) | stephenschoettler/hermes-lcm#740 | Tool calls (file writes, patches, shell commands) live only in `tool_calls` JSON with empty `content`, so `lcm_grep` could never find them. Auto-migrates on open (one rebuild, ~1.5 s for 31k rows). |

## Not carried (works via config)

- 400K cap on 1M-window models: `LCM_MAX_ASSEMBLY_TOKENS=400000` in `~/.hermes/.env` plus `lcm.context_threshold: 0.8` in `config.yaml`. Absolute-threshold PR #422 is open upstream; revisit if it merges.
