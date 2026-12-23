# Lottery Lab: notes for Claude

UK lottery results, statistics and exact odds, with picks that are openly tested against chance. Live: https://novaimario.github.io/lottery-lab/

## Commands
| Do | Command |
|---|---|
| fetch new results | `node scripts/update.mjs` |
| run it locally | `python -m http.server 8000` |

## Where to start reading
- `README.md`, "Why the predictions can't work" and "Files".

## Going live
Push to `main`: GitHub Actions publishes it. Several times a day it also fetches results and commits them.

## Watch out
- Plain ES modules with no build step and no dependencies. They don't load from `file://`: use a local server, and
  reload without the cache (Ctrl+Shift+R) after an edit.
- **A bot commits to `main` every day: `git pull` before you start and before you push.**
- No automatic tests: open the page and look.
- Stay honest: nothing here can predict a draw, and the page says so. `--seed` rebuilds the whole history and makes many requests; don't run it without a reason.
- Keep the numbers in `README.md` true: measure again when you change what they describe.
- Never commit keys, passwords or `.env` files.
