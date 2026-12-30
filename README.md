# Promise Watchdog

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Python 3 stdlib only](https://img.shields.io/badge/python-3%20stdlib%20only-teal)
![Price: $1](https://img.shields.io/badge/price-%241-green)
![Tests: 29 passing](https://img.shields.io/badge/tests-29%20passing-brightgreen)

**Every promise becomes a watcher.** Promises made in chat — by an
agent or a person — go into a local register with what was promised,
one owner, a deadline, and the evidence that will count as done. A
scan then classifies each promise as upcoming, due soon, overdue, or
snoozed, and assigns a non-annoying escalation level.

> Showcase page. The full package (SKILL.md, script, examples,
> reference, tests) is sold as an Agensi skill for $1; this page
> describes it and shows the real command surface.

## How it works

- **Register** — four mandatory fields: `--what`, `--owner`,
  `--deadline` (ISO 8601), `--evidence-required`. Vague promises are
  pinned down before they count as watched.
- **Scan** — due-soon and overdue detection at any moment, with an
  escalation ladder: gentle (due soon), firm (overdue up to 24h),
  urgent (24-72h), critical (over 72h: stop nudging, escalate once,
  renegotiate openly).
- **Brakes** — a per-promise nudge cap (default 3 recorded nudges)
  and quiet hours (default 22:00-07:00 UTC) that defer overnight
  pings instead of sending them.
- **Evidence or it is not done** — completion with empty evidence is
  refused. Snoozing requires a reason and a future resume time, both
  kept in the promise history.

## Honest scope

The script checks **only when it is run**. There is no background
process and no built-in scheduler: automatic alerts need a host —
cron, a scheduled CI job, or an agent heartbeat that runs `scan` on
a cadence and delivers the nudges. Evidence is recorded, not
verified. Times are stored in UTC; quiet hours are read in UTC.

## Quick start

```bash
python3 scripts/promise_watchdog.py --store promises.json add \
  --what "Send the client the revised quote" --owner "Alex" \
  --deadline 2027-01-03T09:00:00Z \
  --evidence-required "link to the sent quote email"

python3 scripts/promise_watchdog.py --store promises.json scan
# Promise scan: 0 overdue, 1 due soon, ... level=gentle nudge=yes

python3 scripts/promise_watchdog.py --store promises.json complete \
  --id p-001 --evidence "quote email sent, thread 'Revised quote'"

python3 tests/run_tests.py   # 29 deterministic checks
```

Python 3.8+, standard library only, no network. `--json` for
machine-readable output; exit codes 0 (nothing overdue), 1 (scan
found overdue promises), 2 (bad input, including bad dates).
Permissions: reads and writes only the register file named by
`--store`.

## Compatibility

Tested locally with Python 3.12. The SKILL.md format is adaptable to
agent environments that read skill or instruction files — for
example Claude, ChatGPT, Cursor, Codex, Gemini, Copilot, and
Windsurf — and to other SKILL.md-compatible tools; it was not
separately tested inside each of those products.

## License

MIT. See the LICENSE file in the package.

## Agensi

Listed on Agensi: https://agensi.io/skills/promise-watchdog (pending review at the time of publishing; the page goes live once approved).
