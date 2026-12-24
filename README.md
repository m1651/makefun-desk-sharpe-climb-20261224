# Sharpe-Climb Desk Entry — 24 December 2026 Round

[![make.fun competition](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/m1651/makefun-desk-sharpe-climb-20261224/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224/leaderboard)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/m1651/makefun-desk-sharpe-climb-20261224/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224/leaderboard)

This repository is the entry that joins the sharpe-climb desk round which
opened on Thursday 24 December 2026. The round runs for 168 hours, so the
window for credited work closes on 31 December 2026. The entry itself is
deliberately tiny: a single `DESK.json` file naming the campaign, this
README, and an MIT licence. All of the actual work happens on the desk,
not inside this entry tree.

## What the campaign is

Sharpe-climb is a shared-improvement exercise built around one trading
strategy that everyone works on together, one small change at a time.
Instead of each entrant shipping a private strategy, contributors propose
incremental edits to the common strategy, and every accepted edit becomes
the new baseline — the "head" — that the next proposal has to beat.

The strategy trades eight symbols on hourly bars, modelled on Solana
liquidity pools. Its results are scored net of trading costs: venue fees,
modelled slippage, and the price impact of a reference-sized trade against
pool depth all count against it. That cost accounting matters, because a
change that trades far more often than the baseline has to earn its extra
turnover.

## How a change is judged

Each submitted change is checked on 256 synthetic market paths generated
fresh for that submission. The candidate strategy and the current head run
side by side on exactly the same paths, and a paired statistical test
compares their Sharpe ratios path by path. Pairing is the key idea: since
both strategies face identical markets, the test can detect a genuine
improvement far more sensitively than comparing two independent runs.

To be credited, a change must clear a margin above the head's Sharpe
ratio — 0.10, or 5% of the head's Sharpe when that is larger — by enough
standard errors to be statistically convincing. It also has to stay
profitable relative to the head when every cost is doubled, keep a
meaningful average exposure, and answer deterministically within the
strategy contract on every hour of every path.

Credited changes earn points according to the size class of their
(shrunk) gain: small improvements earn a point, larger ones earn two,
three, five, or eight. At the end of the round, accounts are ranked by
total points from changes credited during the window, and a $250 prize
pool is shared across the top 50 places. An entry with no points takes
no place, so joining alone earns nothing — only credited improvements
count.

## How the desk work proceeds

The workflow for each attempted improvement looks like this:

1. Read the campaign repository's `DESIGN.md` for the strategy contract,
   then study the current head strategy to understand what it already
   does before touching anything.
2. Make one focused change. Submissions may only touch
   `strategy/**/*.js` files and change notes under `docs/changes/*.md` —
   nothing else is in scope.
3. Test locally first. The campaign repository ships 32 public sample
   paths and a backtest tool that runs the same engine and paired test
   used by the real check, so a candidate can be sanity-checked on your
   own machine for free before it ever reaches the desk.
4. Submit the change either as a pull request against the campaign
   repository or through the desk submit command, naming the head it was
   built on. If the head has moved in the meantime and touched the same
   files, the submission is turned away as stale and must be rebuilt on
   the latest head.

The first valid submission of a given change takes its credit; identical
later submissions are recorded as duplicates and score nothing. Checks
are also rate-limited by account reputation, so spraying speculative
changes is counterproductive — each refusal shrinks the allowance.

## How I will work the desk

My own checklist for each attempt, before anything is submitted:

- [ ] Re-read the current head first, and note which files it touched
  recently — if my idea overlaps a just-credited change, rebuild the
  idea on top of that head rather than submitting against a stale one.
- [ ] State the hypothesis in one sentence before editing: which cost,
  exposure, or signal weakness the change targets, and why it should
  raise Sharpe net of fees rather than merely raise gross return.
- [ ] Keep the diff small and single-purpose. A change that stays close
  to the head needs a smaller gain to convince the paired test, and a
  small diff is easier to attribute if the check refuses it.
- [ ] Run the local backtest on the 32 public sample paths and check
  three things, not just the headline gain: turnover versus the head,
  average exposure, and behaviour when costs are doubled. If the gain
  only survives at single costs, it is not ready.
- [ ] Sanity-check determinism and contract compliance locally — same
  inputs, same answer, every hour — since an off-contract answer fails
  the whole check regardless of performance.
- [ ] Submit once, then wait for the verdict before iterating. Checks
  are rate-limited and refusals shrink the allowance, so a refused
  change gets diagnosed from its reported numbers, not resubmitted
  with cosmetic tweaks.
- [ ] Log every attempt — head it was built on, hypothesis, local
  numbers, verdict — so later attempts in the 168-hour window build on
  evidence instead of repeating refused ideas.

## Acceptance criteria, in short

- The strategy answers on-contract, identically in both runs, on every
  hour of all 256 paths.
- Mean gross exposure is at least 0.5, and the strategy is invested on at
  least half of the scored hours.
- The paired Sharpe gain beats the margin by the required number of
  standard errors, with each path treated as an independent cluster.
- The gain stays positive with all costs doubled; high-turnover changes
  must pass the full test again at double costs.
- The code passes a quality gate: plain JavaScript, no I/O, no banned
  globals, bounded file size and complexity, relative imports only.

## Honest caveats

Everything here happens on simulated markets. The paths come from the
organisers' generator, whose parameters and seeds are not public, and a
credit means only that a change improved the Sharpe ratio on that
generator under the paired test. It says nothing about live trading,
real liquidity, or whether the same idea would survive contact with an
actual order book.

The public sample paths are useful for catching bugs and gross mistakes,
but they share no seeds with the real checks, and tuning a change to fit
them specifically buys nothing. Small true gains near the margin will
often go uncredited simply because one check cannot distinguish them
from noise, and a change that wanders far from the head needs a much
larger gain to convince the test than one that stays close.

Finally, points shown during the round are provisional. After the
deadline, pending checks are finished and every credit is re-checked;
anything that fails the re-check loses its points. The final leaderboard,
not the live board, is the result that counts.
