# bootdev-activity-log

A log of my activity on [Boot.dev](https://www.boot.dev/u/virtualcross04), mirrored into my GitHub contribution graph.

**The commits in this repo are automated and backdated.** Each one stands for a lesson or challenge I completed on Boot.dev that day, not code written here. They're made by [bootdev-activity-sync](https://github.com/LivBirks/bootdev-activity-sync).

## How it works

Every 4 hours a GitHub Actions workflow:

1. reads my public Boot.dev activity heatmap
2. works out how many activities each day has that aren't in this repo yet
3. makes one commit per missing activity, dated midday UTC on the day it happened
4. pushes them here

Each commit adds one line to [`LOG.md`](LOG.md), for example `2026-12-02 · activity 3 of 4`, and updates [`synced.json`](synced.json) in the same commit. `synced.json` records how many commits each day already has, so running the sync again never double-counts.

## Files

| File                                                       | What it is                                              |
| ---------------------------------------------------------- | ------------------------------------------------------- |
| [`LOG.md`](LOG.md)                                         | One line per Boot.dev activity, oldest first            |
| [`synced.json`](synced.json)                               | How many commits each day has, used to avoid duplicates |
| [`.github/workflows/sync.yml`](.github/workflows/sync.yml) | The scheduled sync                                      |
| [`.github/dependabot.yml`](.github/dependabot.yml)         | Keeps the workflow's pinned actions up to date          |

## Running it

The workflow runs on its own at minute 17 of every 4th hour (UTC). To run it by hand: **Actions → sync → Run workflow**. Leave **dry run** ticked to see what it would commit without changing anything.

It reads these repository variables (**Settings → Secrets and variables → Actions → Variables**):

| Variable                | Purpose                                                                                  |
| ----------------------- | ---------------------------------------------------------------------------------------- |
| `BOOTDEV_USERNAME`      | Whose Boot.dev activity to sync                                                          |
| `GIT_NAME`, `GIT_EMAIL` | Commit author; the email is my GitHub noreply address so the commits count on my graph   |
| `START_DATE`            | Optional, `YYYY-MM-DD`. Days before this are skipped; leave it unset to sync all history |

The script itself, its tests and how it handles the Boot.dev API live in [bootdev-activity-sync](https://github.com/LivBirks/bootdev-activity-sync).
