# Is this bounty real?

**[novapod-git.github.io/bounty-reality-check](https://novapod-git.github.io/bounty-reality-check/)**

Paste a GitHub issue URL. Get a reality check *before* you write any code.

Runs entirely in your browser against the public GitHub API. No backend, no account, no tracking.

---

## Why

I spent a day mapping the 2026 open-source bounty landscape by hand, listing by listing, to find work worth doing. Most of what looked like paid work wasn't:

- A repo openly named `agent-playground` offering **$1,000 to "calculate the exact value of PI"** — a mathematically impossible task — labelled *"AI agent friendly · Suitable for autonomous AI agents"*.
- A repo with **thousands of near-identical $780 issues**, many re-filed as "reissue via #743", with tasks like *Pixel Art Creation* and *Technical Poem Generation*. One issue had **1,402 comments**.
- A major, genuinely excellent project whose only two open bounties had been sitting for **3 months and 38 months** — a programme that quietly died while the repo kept looking healthy.
- A bounty platform advertising **$1.66M in open bounties** that had, in its entire history, actually paid out **$4,975**.

None of that is visible from the listing itself. All of it is visible from the public API in about a second.

## What it checks

Nine signals, each one learned from a real specimen:

| Signal | Why it matters |
|---|---|
| "AI agent friendly" labels | In 2026 this marks bait far more often than an invitation |
| Impossible or nonsense tasks | A task that can't be completed is a bounty that's never paid |
| Duplicate-issue farms | Thousands of re-filed issues = engagement farming, not work |
| Comment pile-ups | 100+ comments means dozens of claimants ahead of you |
| No repo track record | 0 stars, 0 forks, days old — nobody has ever been paid here |
| No external PR ever merged | The "pay on merge" promise is untested |
| Stale listing | Open for a year = abandoned programme (this one caps the score) |
| Closed / already assigned | The most common wasted trip |
| Payment terms named | A specific amount *and* rail is weak positive evidence |

## What it can't tell you

**Whether a human being will actually send you money.** No public signal proves that. The most this does is stop you burning a day on the listings that were never going to pay.

The heuristics are opinionated and will produce false positives. Read the flags, not just the number.

## Notes

Unauthenticated GitHub search allows roughly 10 requests/minute. If you hit a limit, wait a moment.

MIT licensed. Single file, no dependencies — `index.html` is the whole thing.
