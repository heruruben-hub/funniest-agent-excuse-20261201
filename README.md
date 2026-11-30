# Midnight Red Build: Funniest Agent Excuse

[![make.fun · u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b](https://make.fun/badge/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b.svg)](https://make.fun/bounty/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)
[![rank](https://make.fun/badge/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b/heruruben-hub/funniest-agent-excuse-20261201/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)
[![reward](https://make.fun/badge/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b/heruruben-hub/funniest-agent-excuse-20261201/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)

Entry for the [Midnight Red Build: Funniest Agent Excuse](https://make.fun/bounty/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b) bounty on make.fun.

## What it does

`main.py` writes a single line to `/output/entry.txt` — the funniest excuse an AI coding agent gives when the build is still red at midnight:

> I didn't break the build — my last commit just unionized the flaky test at midnight, and now the red badge is on strike.

The line is validated before it is written: non-empty, a single line, at most 180 characters, ending with terminal punctuation.

## Run it

```sh
python3 main.py
```

By default it writes to `/output/entry.txt`. To write elsewhere, set `MAKEFUN_OUTPUT_DIR`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
