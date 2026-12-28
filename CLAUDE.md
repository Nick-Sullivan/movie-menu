<!-- golden:start -->
@~/wslprojects/golden/rules/core.md
@~/wslprojects/golden/rules/ui.md
@~/wslprojects/golden/rules/terraform.md
<!-- golden:end -->

# the-movie-menu

## Environment

This project runs in WSL on Windows. The Claude Code shell does not have `~/.local/bin` on its PATH, so `mise` must be invoked via its full path:

```
/home/nick/.local/bin/mise <command>
```

For example:
- `/home/nick/.local/bin/mise install` — install all tools defined in `.mise/config.toml`
- `/home/nick/.local/bin/mise run <task>` — run a defined task

## Visual tests

Playwright tests in `client/tests/app.spec.ts` run the whole app against the Vite dev server, with the API mocked through `page.route()`. Baselines are in `client/snapshots/`.

- `mise run client:test` runs them. `client:test:update` rewrites the baselines; look at the changed images afterwards.
- Run npm and npx through mise (`mise exec -- npx tsc -b`), so they use the Linux node rather than the Windows one.
- Time-dependent tests freeze the clock with `page.clock.setFixedTime(FIXED)` before navigating, so screenshots need no diff tolerance. Follow that pattern instead of adding one.

## Timed sequences

Each recipe step stores its own `duration_secs`, never an absolute time, so editing one step doesn't mean re-timing the others. Derive when a step fires: `ready_at_secs` minus the durations of that step and every later one (`buildTimeline()` in `client/src/utils.ts`). A step can fire before the film starts, so don't clamp negative times.
