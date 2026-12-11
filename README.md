# The trading bot, and the strategy that died honestly

**A crypto trading bot that spends more effort proving a strategy is worthless than making one look
good. Includes the negative result that killed our best-looking idea.**

This page is a write-up. The code is not published; see [License](#license).

---

## The problem

A backtest can be made to say almost anything. The three usual ways it lies:

1. **Survivorship.** You test on the coins that still exist, which is the set of coins that went up.
2. **Costs.** Fees and spreads are assumed away, and the strategy's entire edge was smaller than both.
3. **Choice.** You try forty variants, keep the best, and report it as though you had picked it in
   advance.

Any of the three is enough to turn noise into a business plan. So before writing a strategy, we built
the instrument that would judge it.

## What we built

A deterministic testing harness, separate from the bot, with:

- a **survivorship-free panel** — every pair ever listed on the venue, with dead coins kept and marked
  to their last tradable price, split into separate series where a ticker was reused;
- **maker and taker costs** modelled explicitly, with a fee-sensitivity sweep rather than a single
  assumption, so a result that only works at zero fees is visible as such;
- **walk-forward evaluation** and a deflated measure for how much the best result is flattered by the
  number of things tried;
- **pre-registered kill criteria** — written down before the run, honoured after it;
- **random controls** — the same strategy machinery run on matched random picks, so "it worked" can be
  compared against "it worked because the market went up".

The last two are the ones that matter. A criterion nobody re-reads is the same as no criterion, and a
strategy that beats zero but loses to a monkey is not a strategy.

## The result we published against ourselves

A rank-based rotation family — buy the strongest recent movers out of a liquid universe, rebalance,
repeat — looked excellent on the usual data. On the honest panel with a point-in-time liquidity gate it
**lost 66 % out of sample**, and sat at the **8th percentile of 120 matched random draws**. Worse than
random, with an explanation: buying what is running means buying some of what is about to be delisted.

The earlier flattering numbers were decomposed rather than argued about. Roughly:

- the liquidity gate was worth a few percentage points either way;
- survivorship plus breadth cost about 164 percentage points;
- 63 % of the names held lost money, and the single best contributor was itself a dead coin.

That family is closed. It will not be re-searched on the honest panel. A new idea starts from a written
hypothesis with a kill criterion attached.

## What the engineering looks like

- **Key separation is absolute.** The production key is read-only and never used to trade. Trading keys
  exist only for the venue's testnet, and are never written to a file on the machine — they arrive as
  process environment at start and nowhere else.
- **The trade path is deterministic.** No language model, no scoring service, no web request decides an
  order. Advisory material may annotate or veto later, through a file the executor reads; it may not
  signal.
- **The live database is the first experiment.** Every trade records the best and worst price it
  reached, the difference between the price wanted and the price got, and how long each order took to
  fill. Those columns answered questions that a parameter sweep was about to ask again — most bluntly
  that our stop and trailing stop were never reachable.
- **A live measurement that contradicts a backtest wins.** If they disagree, the instrument has an
  assumption to find, not the live system a bug.
- **Guards that exist as code but are not wired are not guards.** We found two of ours sitting dormant
  while the plan described them as active. That is now the first thing audited.

## Status

Running on a testnet soak, not with real money, and it will stay there until the harness says otherwise.
One research lead survives the honest panel. We are not going to describe it here, and its absence from
this page is the most honest thing on it.

## License

Text on this page: © 2026 VCloud Casa Consulting. All rights reserved.

**The strategy code and harness are not published and are not licensed.** See `NOTICE`.
