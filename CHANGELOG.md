# Changelog

What changes for a surface that moves to a version. Each one depends on an exact version, so nothing changes until it does.

## 0.1.1

**New**

- `promptBox`: reads what a session's input box holds from the terminal's screen (`readPromptBox`), and says whether that is the surface's own message, typed and not yet sent (`boxHoldsMessage`).
- `sendGuards`: `mustWaitForBox` and the type `PromptBox`. A message waits while the box holds text that was not sent, however old that text is.
- `limitRotate`: the rule for a session that stops on Claude Code's usage limit. It recognises the limit in the session's own record, and decides whether to switch accounts and which stopped sessions to tell to continue.
- `midTurn`: `midTurnMessage` recognises a message that a session took in the middle of a turn.
- `sendQueue`: `countCommandRuns`.

**Changed**

- `sendQueue`: `countDeliveries` counts a message taken in the middle of a turn, and a slash command with its arguments. So a message that arrived is not typed again.
- `contract4`: the `advisor` field is accepted and has no effect, because Claude Code turns its advisor off on 5 January 2027. A request with one answers `advisorIgnored: true`, and no value is refused.
- `inboxReadme`: the text says so, and lists what a message may start with. Its revision is 8.
- The framework's cases for contract 4 are the ones at `3fe7405a`.

**Removed**

- `contract4`: `RUNGS`, `ADVISOR_BY_RUNG` and `advisorModelFor`, and the fields `advisor` and `advisorRung` of its answer. `contract4LaunchArgs` no longer takes `advisorModel`.
- `sendGuards`: `COMPOSE_STALE_STASH_MS`, `STASH_MIN_VERSION`, `hasPromptStash` and `composeStaleMs`. A draft is no longer moved out of the way.

## 0.1.0

The first version: the code the AIOS App and Glass had each kept a copy of.
