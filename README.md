# pi-btw

`/btw` opens a side chat in [pi](https://pi.dev). The side chat sees the main conversation. It does not add to the main context.

This is a fork of [`extensions/btw.ts`](https://github.com/mitsuhiko/agent-stuff/blob/a3f8ab1108a48fec9e175f6cd5d9aaa4694ce29d/extensions/btw.ts) by Armin Ronacher (Apache-2.0), commit `a3f8ab1`.

## The fix

The upstream file passes `modelRegistry` to `createAgentSession`. `createAgentSession` has no such option. So it makes a new `ModelRuntime` from `auth.json` and `models.json` only.

A provider that an extension registers is not in that new runtime. Then `/btw` fails with `No API key found for "<provider>"`.

This fork passes the main session's `modelRuntime` to each side session. The side chat now uses the same providers and auth as the main chat.

## Tested with

- pi 1.10.0
- [pi-claude-code](https://github.com/earendil-works/pi-claude-code) as the provider. This is a Claude Pro or Max subscription through the Claude Code CLI, with no API key.

pi-claude-code is not a dependency. The fix applies to all providers.

## Install

```bash
pi install https://github.com/laminko/pi-btw
```

## Use

- `/btw` opens the side chat.
- `/btw <question>` opens it and asks at once.
- Esc closes it. Then you can put a summary into the main chat.

## Limit

The fix reads `ctx.modelRegistry.runtime`. That field is private in pi. If a pi update removes it, the side session goes back to the old behaviour.

## License

Apache-2.0. See `LICENSE`. Changes from upstream: see `CHANGELOG.md`.
