# Changelog

## [0.1.0] - 2026-12-17

- Forked `extensions/btw.ts` from mitsuhiko/agent-stuff at `a3f8ab1`.
- Fixed: the side session and the summary session now get the main session's `modelRuntime`. Before, they failed with `No API key` for a provider that an extension registers, such as pi-claude-code.
