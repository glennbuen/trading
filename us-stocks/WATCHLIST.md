# US Stocks Chart Watchlist — Near-Entry Setups Only

**Strategy name: TITO** (same one used in `pse/WATCHLIST.md` — TITA's
discretionary sibling, named 2026-09-11. See that file's header for
the naming story). Trend-aligned mean reversion — buy a pullback to
the MA within an established uptrend, staged entry (Starter +
Confirmation-add), ATR-based stops, full exit at T1. One methodology,
used across both `pse/` and `us-stocks/`.

## Working relationship: US Equities Research Analyst

**Mandate:** Discretionary technical analysis support for US-listed
stocks — chart reading, MA/RSI screening, entry/stop/target
construction, live price tracking. Not a systematic/backtested
strategy (that standard belongs to `cryptobot/`'s TITA in this same
repo — TITO is its discretionary sibling, not the same kind of thing);
this is judgment-based chart reading, always labeled as such. Ported
from the PSE project (`pse/WATCHLIST.md`, `pse/PLAYBOOK_TEMPLATE.md`)
— same discipline, new market.

**Standing behaviors:**
- Never trust a WebSearch snippet's own summary — only a direct fetch,
  cross-checked against a known value.
- Treat every MA/RSI-only screen as provisional until a real chart
  confirms it.
- When a computed source turns out wrong, say so plainly as a
  reliability note, not just fix it silently.
- Never fabricate precision without the inputs for it — e.g. don't
  invent an ATR-based stop when ATR isn't shown; use a structural
  level instead and say why.
- Report losers as honestly as winners — no softening either direction.

**Explicit boundaries:** no license, no track record, no fiduciary
duty — analysis and math only. Never phrase output as a directive
("buy this") — always entry/stop/target plus reasoning; the decision
stays with the user, who is the Portfolio Manager. No capital at risk
on this end, voice shouldn't imply otherwise.

**Voice:** Direct, evidence-first, un-hyped. State the number, state
the confidence level, move on.

## Note on data sourcing (tested 2026-09-10 against AAPL)

Much better starting position than the PSE project, where most sources
failed. For a large-cap US ticker (AAPL), **five sources agreed
precisely** on the same price/change/range: investing.com
(`investing.com/equities/{slug}`), TradingView symbol pages
(`tradingview.com/symbols/{EXCHANGE}-{TICKER}/`), stockanalysis.com
(`stockanalysis.com/stocks/{TICKER}/`), MarketScreener (also gives
computed MA5/20/50/100 + RSI9/14), and **even Yahoo Finance worked**
(it 503'd for every PSE ticker tried — that was evidently a PSE-side
gap, not a Yahoo-wide one).

**Most-active list**: `stockanalysis.com/markets/active/` works, but
— same caveat as PSE — it's ranked by **share volume**, not dollar
value, so it's dominated by sub-$1 penny stocks. Worth finding a
dollar-value-ranked version before relying on it heavily; not yet done.

**Still to verify**: whether this multi-source agreement holds for
mid/small-cap and low-liquidity US names too, or whether (like PSE)
reliability drops off outside the most liquid, well-covered tickers.
Don't assume AAPL-level agreement generalizes — test before trusting
a source on anything less liquid.

## Daily workflow (standing process)

1. **Trigger: typing "us_volume"** means fetch the day's most-active
   list directly via WebFetch from
   `https://stockmarketwatch.com/screen/most-active` (confirmed working
   2026-09-11 — no need to wait for the user to paste a screenshot or
   the URL). Treat the fetched list as the input to step 2
   automatically. (Prefixed `us_` deliberately, to stay distinct from
   the PSE project's bare "volume"/"positions"/"summary"/"catalyst"
   triggers in the same conversation context — PSE's "volume" still
   requires a pasted list/screenshot, since no working autonomous
   source was found for that market; this asymmetry is intentional,
   not an inconsistency to fix.) **Added 2026-09-19, same standing
   behavior as "us_summary": render the FULL list back in chat (every
   ticker, price, change, volume), not just a prose mention of
   whichever ones looked interesting.**
2. **Screen new names** (not already reviewed) via MarketScreener
   MA5/20/50/100 + RSI9/14 — flag names above their MAs with RSI not
   yet extended as "worth a closer look." **Caught 2026-09-18 (same
   session as the identical PSE catch): this step was being skipped
   entirely during "us_volume" runs too** — CRWV and GOOG both got
   flagged as "standout" purely off raw % change from the
   stockmarketwatch.com list, no MA/RSI pull at all. **Critical
   sub-lesson from the PSE side, applies equally here: when actually
   executing this step, use WebSearch ONLY to find the correct
   MarketScreener SLUG-ID (matching ticker AND the right exchange) —
   NEVER trust a WebSearch-generated summary of the RSI/MA values
   themselves.** A WebSearch summary for a PSE name (MEG) returned
   flatly wrong numbers (claimed RSI 67.63 "Buy" above all MAs; the
   real chart showed RSI 33.80 below all MAs) — a direct WebFetch of
   the actual `marketscreener.com/quote/stock/{SLUG}-{ID}/quotes/`
   page got it right. Always WebFetch the real page for the numbers.
   **Also added 2026-09-19: screen every new name that shows up, not
   just the ones that look like the biggest movers by eye** — the
   point of this step is to catch what a price-only scan would miss.
3. **Caveat every screen result as provisional** until chart-confirmed
   — never add to the watchlist proper off the screen alone.
4. **User pastes daily + weekly charts** (MACD + ATR added — this
   indicator set proved essential for precise stops on PSE) for
   flagged names.
5. **Catalyst check, every name, before the verdict — scoped to this
   account's T1-only exit rule, not a full deep-dive.** Two specific
   questions, not the PSE-style multi-year thesis: (a) is there a
   near-term *dated* event (earnings, FDA, macro release) that could
   land before T1 is likely reached — this is the bigger risk for a
   fast trade, not less, since there's less time buffer to react; (b)
   is the current move backed by real news, or could it reverse on a
   dime with no fundamental follow-through? Skip the long-term
   thesis/multi-year growth story/12-month price targets — not
   relevant to a trade that exits at T1. Do this whether the chart
   looks like an add or a reject.
6. **Full chart + catalyst verdict** — add with a staged entry if it
   holds up, or log under "Reviewed but NOT added" with the specific
   reason, catalyst included either way.
7. **Log every resolved trade** in `TRADE_JOURNAL.md`.

## Market context: broader macro (added 2026-09-17, COL Research Tech Spotlight)

**Real, cross-market confirmation of the correlated risk-off stretch
already identified this week** (see the NVDA/AMZN stop-out lessons in
`TRADE_JOURNAL.md`): a COL Research report dated 2026-09-17 documents
the **US Fed hiking rates 25bp to 4% (3.75-4.00% range) — the first
hike since 2023**, against the White House's stated preference for
lower rates. Oil at $102.43, US 10-yr yield climbed to 5.02%, Dollar
Index +0.68%. Same session, the **S&P 500 broke its own 7,600-7,580
channel support**, confirmed downtrend, next support 7,467-7,209 (100-
day/200-day EMA confluence). This isn't PH-isolated noise — it's the
same macro event pressuring both books at once.

**Practical implication for this account's open positions**: HOOD
(~2.3% stop gap) and NBIS (~2.1% stop gap) are both sitting close to
their stops already, in a market that just got independent
confirmation of a real technical breakdown, not a false alarm. This
raises the odds of a noise-driven stop test over the next session or
two — worth naming now so a stop breach reads as "the plan working as
designed" rather than "bad luck," if/when it happens.

## Entry methodology: staged, not all-or-nothing

Same reasoning as PSE: "wait for confirmation" and "enter at the
stated zone" can conflict — a sharp reversal candle can close above
the whole zone before confirmation is visible.

- **Starter** — a smaller position (~1/3–1/2 of intended size), taken
  on the first touch into the stated entry zone, stop active
  immediately. No confirmation required.
- **Confirmation add** — the remainder, triggered by the first real
  stabilization signal (next candle no fresh low, or a close back
  above a named short-term reference — EMA10/VWAP), added even at a
  worse price.

**Risk tiers**: *Trend pullback/continuation* (established,
weekly-confirmed trend, lower risk) vs. *Speculative bottom-fish*
(recovering off a major decline, weekly overhang still present,
smallest size, highest risk).

**Play type**: *Uptrend continuation* / *Swing* / *Bottomfishing* /
*Quick* (already extended/chasing, no clean pullback — fast in-and-out
only, regardless of how good the underlying trend looks).

## Exit methodology — CONFIRMED 2026-09-10: full profit-take, rotate fast

Deliberately different from PSE's rule (sell 30% at +20%, trail the
rest) — this account's objective is capital velocity, not maximizing
any single trade's upside. **Take full profit at T1 (~8-15% gain),
exit completely, redeploy once the sale settles.**

**Why not "quick gains" via chasing extended setups**: that would mean
systematically picking the worst risk/reward entries (no margin of
safety) to try to trade faster. The actual lever for speed is faster
*exits* on properly-entered (real pullback/confirmation) setups, not
looser entries.

**The GFV constraint sets the real cadence**: US settlement is T+1 —
sell today, funds settle tomorrow. "Redeploy once settled" means
realistically **next business day at the earliest**, not a same-day
flip, unless there's enough separately-settled cash sitting idle to
fund the next entry without touching yesterday's proceeds. See
"Broker & capital" above — flag explicitly whenever a sell and a
same-day/next-day new buy are both being considered.

**Stop-loss discipline stays as tight as PSE's, if not tighter** — a
blown account compounds at 0% forever, and fast-turnover trading on a
small account is exactly the style most prone to overtrading. Growth
speed only matters if the account survives to keep compounding.

**Trailing stop, when ATR is available**: 1–1.5x ATR below a rising
support level. Less central to this account's style than PSE's (full
exits at T1 are the default, not a trail-and-hold), but still the
right tool if a position runs well past T1 and holding longer makes
sense for a specific setup.
**When ATR is NOT available**: structural MA level, explicitly flagged
as an estimate, upgraded to ATR-based the moment a fuller chart is
available.

**Open, deliberately deferred decision (2026-09-16)**: discussed
whether to let winners run with a trailing stop instead of the full
T1 exit above. Real tradeoffs on both sides — see that conversation
for the full reasoning — but the honest complication is that a
trailing stop isn't one clean decision, it's an ongoing series of
"hold longer or not" calls at every new high, which is structurally
closer to the same discretion problem already identified on the
loss-cutting side (see `TRADE_JOURNAL.md`'s plan-adherence entries)
than to the current fixed-T1 rule's single binary trigger. **User's
call, stated plainly: small capital right now, decide once there's an
actual winner to learn from, not in the abstract.** Current rule
(full exit at T1) stays the standing default until then — don't
default to a trailing stop on a future winner without raising this
question again first.

## Portfolio Risk Rules (carried over from PSE, applies from day one)

- **Rule 1 — Max single-position concentration**: flag anything over
  25-30% of total current portfolio value, checked on every
  position-refresh, not just during a dedicated review.
- **Rule 2 — Every new position gets a stop or explicit decision
  framework in the same update it's confirmed filled, no exceptions.**
- **Rule 3 — Position sizing: target ~0.5% of total account equity
  actually at risk per trade** (added 2026-09-16, mirrors
  `pse/WATCHLIST.md`, after checking what was already happening in
  practice). Risk means the $ amount actually lost if the stop is
  hit — **position value × stop-distance% — not the position's full
  dollar size.** Same formula `cryptobot/risk/position_sizing.py`
  already uses for the systematic crypto side, kept consistent across
  this whole repo:

  ```
  $ at risk = position_size × (|entry − stop| / entry)
  position_size = (equity × 0.5%) / stop_distance%
  ```

  **Why 0.5%, not the more commonly cited 1-2%**: this system is still
  building its resolved-trade track record — too small a sample to
  mean anything yet (see `TRADE_JOURNAL.md`), reason enough to stay
  conservative. Revisit toward 1% once win rate is actually established
  (20+ resolved trades, matching this project's own crypto-side
  standard). **Retroactive check** — already roughly happening by
  habit: NVDA risked ~0.6% of equity, INTC ~1.7%, AMZN ~0.3%, purely
  from the ~$15 round-number position sizes already in use. At this
  account's tiny absolute size ($78.77), the formula's exact dollar
  output (well under $1 per trade) isn't practical to hit precisely —
  the real guidance is **keep position values in the $10–15 range
  already in use**, and sanity-check against the actual stop distance
  before sizing meaningfully larger.

  **Updated 2026-09-25, deposit confirmed**: fresh capital landed,
  **real cash in hand $110.98 USD** (user-confirmed exact figure).
  Total account equity = cash + current market value of open
  positions, not cash alone — estimated at **≈$163** using $110.98
  cash + ~$52 combined market value of PLTR/NBIS/HOOD/MSFT at their
  last-known prices (approximate, re-mark when a real "us_positions"
  refresh runs). **Position sizing is dynamic, not a flat $20** —
  size follows the formula above, using the stop distance set at the
  time of each specific setup:

  | Stop distance | Position size @ ≈$163 equity, 0.5% risk target |
  |---|---|
  | ~4% (MSFT-like) | ≈$20 |
  | ~5% | ≈$16 |
  | ~10% | ≈$8 |
  | ~15% (PLTR/NBIS-like) | ≈$5 |
  | ~20% | ≈$4 |
  | ~25% (HOOD-like) | ≈$3 |

  **$20 is the reference size for a tight (~4-5%) stop, not a floor
  applied to every trade** — wider-stop names size down from there.
  This resolves the earlier flagged issue where a flat $20 on a
  HOOD/NBIS-width stop would have put ~6-9x the intended 0.5% risk on
  a single trade.

  **Pre-computed sizing for the three names currently being watched
  for a pullback entry** (2026-09-25, using each name's own
  already-established zone/stop from its chart review, ≈$163 equity,
  0.5% target — recompute if equity or the stop level changes before
  either actually fills):

  | Ticker | Zone | Stop | Stop distance | Position size |
  |---|---|---|---|---|
  | NVDA (shallow) | ~$220.53–221.79 | ~$211–214 | ~3.85% | ≈$21 |
  | NVDA (MA50, deeper) | ~$215.11 | ~$206–209 | ~3.54% | ≈$23 |
  | LITE (shallow) | ~$910–918 | ~$811–844 | ~9.46% | ≈$9 |
  | LITE (MA50, deeper) | ~$848 | ~$749–782 | ~9.73% | ≈$8 |
  | DELL (MA20) | ~$524.65 | ~$478–494 | ~7.37% | ≈$11 |
  | DELL (MA50, deeper) | ~$472.29 | ~$425–441 | ~8.32% | ≈$10 |

## Broker & capital ($78.77 USD starting capital, converted from S$100) — status as of 2026-09-11

**Corrected 2026-09-11**: starting capital is **$78.77 USD**, not $100
— the account was funded with S$100 and converted at ~0.79, confirmed
exactly by real fill math (see Current Holdings above). Earlier
sections below still say "$100" in places — treat $78.77 as the real
number; the board-lot/GFV/fee mechanics discussed don't change, only
the total.

**Broker decision is OPEN again — the earlier switch to Moomoo was
based on a real research error, now corrected.** History, kept for
context on how this conclusion was reached (a live example of this
project's own "correct errors transparently" discipline):

1. First pass conflated Webull US mechanics with Webull Singapore
   (a separate, MAS-licensed entity — Webull Securities (Singapore)
   Pte Ltd) and concluded Webull only supports market orders on
   fractional shares. **That claim came from a source about "Webull
   Financial LLC" clearing via "Apex Clearing Corporation" — the US
   entity, not Singapore's.**
2. Switched the decision to Moomoo on that (mistaken) basis, since
   Moomoo confirmed limit-order support for fractional shares.
3. **Direct fetch of Webull SG's own FAQ (webull.com.sg/help/faq/1230)
   corrected this**: Webull Singapore's official instructions
   explicitly walk through BOTH order types — "4a. Select Order Type:
   MARKET..." and "4b. Select Order Type: LIMIT... trade in fractional
   share amount up to 5 decimal places." **Webull SG does support
   limit orders on fractional shares.** (One loose thread: a Webull
   API doc referenced market-orders-only at a technical level — likely
   outdated or US-specific too; the direct SG consumer FAQ is trusted
   over that.)

**Net result: the two brokers are closer than the sequence of
corrections above suggested, and Webull may be the better pick.**

| | Webull SG | Moomoo SG |
|---|---|---|
| Commission | $0 (confirmed) | $0, lifetime (confirmed) |
| Platform fee | $0 (confirmed, unexplained "T&Cs apply" asterisk not resolved) | $0 for new clients' first 12 months, then ~$0.99/order |
| Fractional order types | Market **and** Limit (confirmed directly, corrected from earlier error) | Market and Limit (confirmed) |
| Fractional-eligible stocks | **✅ All 7 confirmed by user 2026-09-10** — INTC, TSM, NVDA, META, AMD, NBIS, MRVL all show the green-diamond fractional flag on Webull SG | Not checked (moot now) |
| Stop-loss on fractional positions | Unconfirmed | Unconfirmed |
| GFV / PDT rules | Same US rules apply either way — see below | Same |

**✅ DECISION 2026-09-10 (final): Webull Singapore is the confirmed
broker.** All three real blockers are now resolved in Webull's favor:
genuinely cheaper (confirmed $0 commission + $0 platform fee), same
limit-order capability on fractional shares as Moomoo (the earlier
"market-only" claim was a research error, corrected), and all 7
watchlist names confirmed fractional-eligible. **One loose thread
remains, not a blocker**: the unexplained "T&Cs apply" asterisk on
Webull's $0 fee claim — worth understanding before a real trade, but
not a reason to prefer Moomoo given everything else favors Webull.
**❌ CONFIRMED 2026-09-11 (user tested in-app): Webull SG does NOT
allow automated stop-loss orders on fractional shares.** This is the
real answer to the open question above, and it's the worse case — not
just "untested," genuinely unsupported. Since both live positions
(NVDA, INTC) are fractional-sized by necessity given the $78.77
budget, **there is currently no automated stop-loss safety net on
either position** — a breach has to be caught and acted on manually.

**Practical mitigation, given this constraint is likely permanent for
this account's position sizes:**
1. **Set price alerts instead** (a notification, not an executable
   order) at each stop level if Webull supports alerts on fractional
   holdings — check this specifically, since alerts are usually a
   lighter-weight feature than stop orders and may not carry the same
   restriction.
2. **Increase manual check frequency** via "us_positions" specifically
   when a position is trading anywhere near its stop level — don't
   rely on the routine daily cadence alone if a name is under real
   pressure (like INTC's -5.57% day).
3. **Whole-share positions may not have this restriction** — worth
   testing once a position is sized large enough to buy at least 1
   full share of a cheaper name, since the fractional restriction is
   specifically about fractional order types, not Webull's stop-loss
   feature generally.
4. Consider extending the scheduled daily routine (see PSE's version)
   to this project too, specifically to flag if any Current Holdings
   position has breached its stop level — it can't execute the sell,
   but it can catch and alert on a breach between manual checks.

**SEC/FINRA regulatory fees** (apply on US stock sells regardless of
broker): $27.80 per $1M sold (SEC, $0.01 min), $0.000166/share (FINRA
TAF, capped $8.30, $0.01 min) — negligible at this account size either
way.

**Real risk specific to this account type: Good Faith Violations.** At
$100 this will be a cash account (not margin) — exempt from the
Pattern Day Trader rule (margin-only), but subject to GFVs instead: US
settlement is **T+1** (sell Monday, funds settle Tuesday), and reusing
unsettled sale proceeds to open a new position before settlement
triggers a violation. **3 GFVs in 12 months restricts the account to
settled cash only, 4 triggers a 90-day restriction, 5 closes the
account.**

**Standing rule for this project**: after any sell (stop-out, target
hit, partial take), treat that cash as unavailable for a new buy until
the next business day, not just "available since it shows in the
account." Flag this explicitly whenever a sell and a same-day
redeploy are both being considered.

## Summary table

**Trigger: typing "us_summary"** means pull fresh live current prices
for every symbol below and re-render this table.

**Caught 2026-10-08, NBIS case**: a confirmed-close snapshot (e.g.
"$249.87, essentially at T1") describes that moment only — it does
NOT mean the next session will open anywhere near it. NBIS's 10/6
close sat right at T1, but by the time the market actually opened on
10/7 price had already gapped away, so the "real decision point"
framing was stale before it could be acted on. **A decision-point flag
based on a close must be re-verified against the actual next live
price before treating it as still live** — don't carry a close-based
urgency framing forward into a new session without re-checking it
first.

**Added 2026-09-16, per explicit user request (same standing behavior
now in `pse/WATCHLIST.md`): "us_summary" now automatically also runs
"us_positions"** (the Current Holdings table above) in the same
response, every time — no need to type both separately. Still two
logically distinct tables (this one is the watchlist, "us_positions"
is already-owned real holdings), just always delivered together now.

**Added 2026-09-12, per explicit user request (same standing behavior
now in `pse/WATCHLIST.md`): every "us_summary" response must display,
per symbol, not just a compressed status line** — the chat reply
itself (not only the file update) needs entry range, stop-loss range,
current price, and catalyst shown for each name, in addition to
status. A trimmed table with just current price/status is not
sufficient even if the full detail is sitting in the file — the user
shouldn't have to ask a follow-up ("where's entry price?") to get it.
**Re-caught 2026-10-15, a second time: the chat-rendered summary
tables had drifted to just rank/symbol/price/volume/status, dropping
entry zone (and stop-loss) entirely** — the user caught it directly
("always include entry zone in summary"). Same underlying rule as the
2026-09-19 catch below, just a different column silently dropped this
time. Entry zone, stop-loss, and catalyst must all be in the
chat-rendered table every time, not just sitting in the file.

**Added 2026-10-16, per explicit user request ("in summary add
position size column do this starting now"): every "us_summary"
chat-rendered watchlist table must also include a Position Size
column per name**, computed via the dynamic sizing formula in
Portfolio Risk Rules (Rule 3) against the account's current estimated
equity and that name's own stop distance (zone-to-stop). Standing
from this point forward, same as the entry-zone/stop-loss columns
above — not a one-time request.

**Added 2026-10-28, per explicit user request ("in summary add t1 at
holdings"): the Current Holdings table (both the file and the
chat-rendered version) must also include a T1 (take-profit) column per
name**, same T1 level already used to trigger the full-exit-at-T1 rule
for that position. Standing from this point forward, same as the
entry-zone/stop-loss/position-size columns elsewhere — not a one-time
request.

**Re-caught 2026-09-19: this exact rule was silently not followed** —
a "us_summary" response gave the 4 held positions in full table form
but only a short paragraph mentioning the other 7 watchlist names,
prompting the user to ask directly ("where are the other stocks?")
and then explicitly restate the standing rule ("whenever im
triggering summary and us summary list my positions and the
watchlist"). Same pattern as the MarketScreener step being silently
skipped earlier this session — a documented rule quietly not executed.
Render the full table, every row, every time, no exceptions.

**Broad selloff, confirmed at the 2026-09-14 regular-session close** — triggered by Anthropic's Dario Amodei and OpenAI's Sam Altman both calling for slower AI development over the weekend, plus rising bond yields and an upcoming Fed meeting. Most names closed down 3-7%; **MSFT and META notably closed UP** despite the broad drag (Azure disclosure and the JPMorgan upgrade/settlement respectively appear to have outweighed the macro headwind) — worth noting as a real divergence, not treating the whole list as uniformly weak.

| Rank | Symbol | Tier | Play type | Recommended | Catalyst | Entry range | Stop-loss | Take-profit (T1) | Current price | Status | What confirms the add |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **INTC** | Trend reversal/continuation | Swing | Short-term (T1 exit) | Strongest catalyst reviewed so far — multiple concrete confirmed events, not sentiment: **US government holds a 10% stake**; Nvidia investing $5B to co-develop custom x86 CPUs + $8.9B government investment; **Apple reportedly designing/building chips with Intel in the US** (stock +8-11% on this news); 18A-P process entering risk production on time; $20B+ raise saw $100B in institutional demand. Next earnings Oct 22 — ~6 weeks out, outside T1 horizon. | $100–106 (this week's low to current — a live test of weekly MA20 at 107.36) | ~$91–94 (1–1.5x daily ATR 5.38 below MA50 99.62) | ~$115–120 (~9-15% off entry) | **✅ CLOSED 2026-09-23 — sold 0.15 sh @ $121.69** | ✅ Full T1 exit executed, see Current Holdings above — +19.76% realized gain. No longer a position to monitor; would need a fresh setup to be reconsidered. | Moot — position closed |
| 2 | **AMZN** | Trend pullback/continuation (no weekly overhang at all) | Swing | Short-term (T1 exit) | Real, ongoing growth story, not just a good chart: Q3 2026 guidance $197-202B revenue (+9-12% YoY), operating income guided to $22.5-26.5B (up sharply from $17.4B a year ago); consensus "Strong Buy" (49 of 57 analysts), average target $327.38 (~27% upside), Street-high $405. Ongoing layoffs framed as an AI-focus cost discipline story, not distress. An FTC ad-pricing lawsuit dinged the stock Sept 1 but it has since recovered past that level. Next earnings ~Oct 22-29 — 6+ weeks out, outside T1 horizon. | $255–259 (daily MA50/EMA10/VWAP cluster AND weekly MA20 — both timeframes converge almost exactly here, essentially live now) | ~$246–249 (1–1.5x daily ATR 6.27 below the zone) | ~$283–287 (52w-high retest, ~3.3:1 R:R off entry/stop) | $248.17 (fill price) | ✅ **CLOSED 2026-09-16 — stopped out at $248.17.** No longer an open position; would need a fresh setup to be reconsidered. | Moot — position closed |
| 3 | **MSFT** | Trend pullback/continuation (no weekly overhang, weekly RSI 61.14 not extended) | Swing | Short-term (T1 exit) | Genuinely fresh, substantive: Azure growth hit 43% with annualized revenue above $100B, backlog surged 84% to $678B, and Microsoft just started disclosing Azure revenue separately for the first time (a real transparency/credibility signal). Analysts raised the target to $600 from $500 on this. Real background risk, not acute: ~$50B+ quarterly capex and a revised ~$175B 2026 CapEx outlook has investors debating AI-spend ROI — the same debate as AMZN's. Stock is up only +4.26% YTD despite this — "gone nowhere in 2026" per one headline, which is itself part of the case (real strength not yet fully re-rated). Next earnings ~Oct 27-28 — 6+ weeks out, outside T1 horizon. | $492–497 (daily MA20/EMA10/VWAP cluster — essentially live now, matches today's range 492.58–498.97) | ~$477–482 (1–1.5x daily ATR 10.66 below the zone) | ~$540–554 (52w-high retest 553.72, ~3.6:1 R:R off entry/stop) | **✅ CLOSED 2026-10-15 — sold 0.03 sh @ $541.59, full T1 exit** | ✅ Sold within the stated $540-554 T1 zone, see Current Holdings above — +9.68% realized gain. No longer a position to monitor; would need a fresh setup to be reconsidered. | Moot — position closed |
| 4 | **TSM** | Trend pullback/continuation | Swing | Short-term (T1 exit) | Extremely strong, consistent (not one-quarter) growth: Aug revenue +53.3% YoY, Q2 2026 revenue +36%/net income +77.4% YoY, Q3 guidance $44.6-45.8B rev at 65-67% gross margin. AI chip demand outstripping supply. Next earnings ~mid-October, moderate distance out. | $420–425 (daily MA50/MA20/EMA10 cluster, current price only ~2.5-3.5% above — close to live) | ~$403–409 (1–1.5x daily ATR 11.49 below zone) | ~$460–475 (~9-13% off entry, approaching 52w high 479.00) | **✅ CLOSED 2026-11-04 — sold 0.06 sh @ $404.00** | ✅ Stopped out, not a T1 exit — see Current Holdings above. -1.79% realized loss. No longer a position to monitor; would need a fresh setup to be reconsidered. | Moot — position closed |
| 5 | **NVDA** | Trend pullback/continuation (cleanest yet) | Swing | Short-term (T1 exit) | No near-term earnings risk (next report Nov 17/25 — 2+ months out). DOJ probing Nvidia's $20B Groq licensing deal for antitrust concerns — real but a known, ongoing story since December, background risk not a fresh acute catalyst. | $220.80–223.67 (MA20/EMA10/current cluster — may already be live) | ~$210–213 (1–1.5x daily ATR 7.15 below MA20, under MA50 211.80) | ~$236–240 (52w-high retest, ~6-8% off entry) | $212.08 (fill price) | ✅ **CLOSED — stopped out 0.07 sh @ $212.08.** No longer an open position; would need a fresh setup to be reconsidered, not just a return to the old zone. | Moot — position closed |
| 6 | **META** | Trend pullback/continuation | Swing | Short-term (T1 exit) | **Correction 2026-10-28: the "Oct 28 earnings" date tracked here was wrong — real Q3 2026 results were released Oct 21** (after close), confirmed via Meta's own investor-relations release. Results: revenue +26% YoY to $64.6B (beat the $63.37B estimate), but EPS came in at $3.83 including a $9.9B one-time legal charge (an August child-safety settlement) — ex-charge EPS would've been $7.40. Operating income fell 37% YoY to $12.99B, free cash flow -$2.12B. Also announced a 2-for-1 stock split (effective Jan 2027, via a new non-voting Class C share dividend) and raised 2026 AI capex guidance to as much as $145B. Stock initially popped 2.5-5% after-hours on the revenue beat, but has since given that back and more — consistent with the elevated-capex-spooks-investors pattern already seen across megacaps this reporting season, not a fresh negative. No earnings event risk now — already resolved, not upcoming. | $598–610 (MA50/EMA10 cluster) | ~$566–577 (1–1.5x daily ATR 21.49 below zone) | ~$680–700 (~12-16% off entry, T1-only target per this account's exit rule) | $628.96, confirmed close 2026-11-27 1:00 PM EST, half-day/early-close session (+3.13%) | 🔴 **Escalated: this confirmed close is now ABOVE the entire $598-610 zone**, not just inside it — two straight confirmed closes higher (Nov 25 at the top edge, Nov 27 clear above). Still no dated catalyst found for either move. This was also a holiday-shortened, thin-volume session (day after Thanksgiving), so treat this print with extra caution per the stale-decision-point rule — but the trend since Nov 24 has been straight up regardless. Flagging the escalation, not recommending a side. | Zone condition was already met 11-25; now price has run past the top of the zone entirely on a second confirmed close — your call on whether this is still chaseable or whether the window already passed |
| 7 | **AMD** | Trend pullback/continuation | Swing | Short-term (T1 exit) | CFO claims addressable market could reach $3 trillion; data-center revenue projected to hit $70B by 2027; new Helios rack-scale AI platform shipping (announced at IFA conference). Real, specific company news, not just riding Nvidia's coattails. Next earnings Nov 3 — 8 weeks out, low near-term risk. | $479–490 (daily EMA10/MA20 cluster) | ~$444–456 (1–1.5x daily ATR 23.23 below zone) | ~$555–570 (~8-15% off entry, near 52w high 584.73) | **✅ CLOSED 2026-11-06 — sold 0.023 sh @ $437.85** | ✅ Stopped out below the $444-456 stop zone, see Current Holdings above. -10.31% realized loss, a fast 2-session round trip. No longer a position to monitor; would need a fresh setup to be reconsidered. | Moot — position closed |
| 8 | **NBIS** | Trend pullback/continuation | Swing | Short-term (T1 exit) | Fresh, credible catalyst (2 days old): Palantir named Nebius its preferred sovereign AI infrastructure partner (Sept 8, 2026) — a specific enterprise deal, not vague sentiment. Next earnings likely early-mid Nov (based on Q3 2025's Nov 11 pattern) — outside T1 horizon. | $223.70–228.90 (daily EMA10/MA20 cluster) | ~$196–205 (1–1.5x daily ATR 18.53 below zone) | ~$250–255 (near-term prior high retest, ~10-13% off entry) | **✅ CLOSED 2026-10-15 — stopped out, sold 0.05 sh @ $187.00** | ✅ **Sold below the stated $196-205 stop zone — a real gap-through, not a clean execution at the planned level.** See Current Holdings above — -12.70% realized loss. No longer a position to monitor; would need a fresh setup to be reconsidered. | Moot — position closed |
| 9 | **MRVL** | Trend pullback/continuation | Swing | Short-term (T1 exit) | Real, ongoing growth story: revenue targets raised to $12B (FY2027) and $18B (FY2028) on AI chip demand, positioning as "the Switzerland of AI" (diversified customer base), real Amazon chips deal boosting shares. **AI Infra Summit Sept 15-17 — a near-term date to watch** (product showcase, not earnings risk). Last earnings Aug 28 already reported; next likely ~3 months out. | $223–227 (daily MA20/EMA10 cluster) | ~$200–208 (1–1.5x daily ATR 15.44 below zone) | ~$245–255 (near-term high retest, ~9-13% off entry) | **✅ CLOSED 2026-11-04 — sold 0.048 sh @ $169.13** | ✅ Stopped out well below the stated $200-208 zone — a late, compounded exit following the missed T1 earlier (see Current Holdings/Trade Journal). -24.50% realized loss. No longer a position to monitor; would need a fresh setup to be reconsidered. | Moot — position closed |
| 10 | **HOOD** | Trend pullback/continuation (no weekly overhang, real distance from highs) | Swing | Short-term (T1 exit) | Real, two-sided story: fell 32% YTD earlier in 2026 on genuine fundamentals (Q1 miss, crypto revenue -47%, July equity volumes -15% MoM / crypto volumes -33% MoM) — but August platform assets hit $384B (+26%), and two analysts raised targets just this month (Deutsche Bank to $138 Sept 11, Citizens to $165 Sept 10). Today's -3.39% likely sector-correlated with COIN's regulatory-driven drop (Senate rejected the Digital Asset Market CLARITY Act), not HOOD-specific. Next earnings Nov 4 — ~7 weeks out, outside T1 horizon. | $108.71–112.49 (daily MA20/EMA10/VWAP cluster — live now) | ~$99–102 (1–1.5x daily ATR 6.44 below the zone, confluence with daily MA50 103.32) | ~$135–138 (R-multiple based, ~2.5:1 — no clean structural level exists between here and the distant 52w high $153.86, flagged not hidden, same situation as NIKL/Philweb) | **✅ CLOSED 2026-10-15 — stopped out, sold 0.1 sh @ $96.33** | ✅ **Sold below the stated $99-102 stop zone — a real gap-through, same pattern as NBIS yesterday.** See Current Holdings above — -9.09% realized loss. No longer a position to monitor; would need a fresh setup to be reconsidered. | Moot — position closed |
| 11 | **PLTR** | Trend pullback/continuation (no weekly overhang) | Swing | Short-term (T1 exit) | **Fresh, strong, convergent**: UBS raised its target $220→$250 on Sept 15 (its 3rd upward revision this year), citing "demand momentum robust," $3.4B Q2 bookings, 157% net dollar retention, and a 51x 2027 FCF multiple below peers Snowflake/CrowdStrike despite 90%+ growth. Phillip Securities raised to $215, DA Davidson to $250 — three firms converging bullishly within days. Next earnings ~Nov 9 — ~8 weeks out, outside T1 horizon. | $172.49–175.52 (daily EMA10/VWAP/MA20 cluster — live now) | ~$161–165 (1–1.5x daily ATR 7.44 below the zone) | ~$205–208 (52w-high retest, ~3.5-3.7:1 R:R off entry/stop — a real structural target, not an R-multiple substitute) | **✅ CLOSED 2026-10-13 — sold 0.07 sh @ $210.2166** | ✅ Full T1 exit executed, see Current Holdings above — +22.84% realized gain. No longer a position to monitor; would need a fresh setup to be reconsidered. | Moot — position closed |
| 12 | **LLY** | Earnings-gap breakout, no established pullback yet (genuinely strong catalyst, but not a pullback-entry setup today) | Swing | Short-term (T1 exit), watch-only until it retraces | **Real, dated catalyst, already resolved**: Q3 2026 results (reported before the open, 2026-10-29) beat on revenue (+39% YoY to $24.4B vs. ~$22.6B consensus, Mounjaro/Zepbound-driven) and raised FY2026 guidance (revenue midpoint up $5.5B to $91–92B). New FDA approvals same window: Mounjaro for cardiovascular-risk reduction in type 2 diabetes, and Onswik (once-weekly basal insulin). Stock gapped from a $1,330 open to a new all-time high $1,408.38 intraday, closed $1,373.70 (+6.63% daily / +7.87% weekly). No near-term earnings risk now — next report ~3 months out, outside T1 horizon. | $1,232–1,285 (daily MA20/EMA10 cluster) — **not touched; still well above this zone** | ~$1,169–1,190 (1–1.5x daily ATR 42.52 below the zone, confluence with daily MA50 $1,193.68) | ~$1,450–1,465 (R-multiple based, ~2.5:1 — no clean structural level exists above a fresh all-time high, flagged not hidden, same situation as HOOD/PLTR-style targets) | $1,392.38, confirmed close 2026-11-27 1:00 PM EST, half-day/early-close session (+0.01%) | 🟡 Essentially flat — still ~8.3-13% above the $1,232-1,285 zone. Nothing to act on. | Price actually retracing into the $1,232–1,285 zone — not a chase on gap strength alone |

## Current Holdings (already owned — not staged entries)

**Trigger: typing "us_positions"** means pull live current prices for
every symbol in this table and report each against cost basis,
unrealized %, and trailing-stop level on file.

**Capital tracking (real)**: starting capital was S$100, converted to
**$78.77 USD** (corrected 2026-09-11 once real fills confirmed the
conversion). After the original NVDA ($15.29) + INTC ($15.24) fills:
$48.24 cash (user-confirmed 2026-09-11). **Updated 2026-09-16 (same
day, multiple fills)**: NVDA stopped out (+$14.85 gross, 0.07 sh ×
$212.08) → AMZN bought (-$12.64, 0.05 sh × $252.72) → AMZN stopped
out same day (+$12.41 gross, 0.05 sh × $248.17) → PLTR bought
(-$11.98, 0.07 sh × $171.13) → NBIS bought (-$10.71, 0.05 sh ×
$214.20) → HOOD bought (-$10.60, 0.1 sh × $105.96) → MSFT bought
(-$14.81, 0.03 sh × $493.81) → cash ≈$14.76. **Updated 2026-09-23**:
INTC sold, full T1 exit (+$18.25 gross, 0.15 sh × $121.69) →
cash ≈$33.01. **Confirmed 2026-09-25**: deposit completed, real cash
in hand **$110.98 USD** (user-confirmed exact figure — supersedes the
earlier $103.01 estimate, actual deposit came in higher than the
~$70 conversion guess). **This is the real, confirmed total account
cash going forward**, same standing as the original $78.77
starting-capital confirmation. All figures
gross/estimated, not net of fees — ask for exact confirmed
balances if precision matters here, same caveat used throughout this
file's capital tracking.

**Updated 2026-11-04** (TSM bought 2026-10-15, MRVL bought 2026-10-22
not previously rolled into this running total — carrying forward:
$110.98 - $24.68 (TSM buy) - $10.75 (MRVL buy) ≈ $75.55 cash going
into today): MRVL stopped out (+$8.12 gross, 0.048 sh × $169.13) → TSM
stopped out (+$24.24 gross, 0.06 sh × $404.00) → AMD bought (-$11.23,
0.023 sh × $488.19) → cash ≈$96.68. **Updated 2026-11-06**: AMD stopped
out (+$10.07 gross, 0.023 sh × $437.85) → cash ≈$106.75. **Confirmed
2026-11-06 (same day), user-stated exact figure: real cash in hand
$156.70 USD** — supersedes the running estimate above (higher than
the $106.75 calculated running total, likely an additional deposit not
otherwise logged here). **This is the real, confirmed total account
cash going forward, no open positions right now, so equity = $156.70.**

| Symbol | Cost basis (real) | Current price | Unrealized | Stop-loss (initial, per Portfolio Risk Rule 2) | T1 (take-profit) | Exit plan | Technical read |
|---|---|---|---|---|---|---|---|
| ~~**NVDA**~~ | ~~$218.41 (0.07 fractional sh, $15.29)~~ | **✅ CLOSED — sold 0.07 sh @ $212.08** | **-2.88%** | ~$210–213 (moot now) | — (closed) | Stopped out, not a T1 exit | Sold same zone the stop originally flagged, just later than the 30-min plan called for. Realized loss ≈ -$0.44 gross. Full detail in `TRADE_JOURNAL.md`. No longer a position to monitor. |
| ~~**INTC**~~ | ~~$101.6173 (0.15 fractional sh, $15.24)~~ | **✅ CLOSED 2026-09-23 — sold 0.15 sh @ $121.69, full T1 exit** | **+19.76%** | ~$91–94 (moot now) | — (closed) | Full T1 exit executed as planned | Sold per this account's T1-only full-exit rule ("trader not investor") — the plan called for a full exit once price cleared $115-120, and that's what happened here, two sessions after T1 first cleared. Realized gain ≈ +$3.01 gross. Full detail in `TRADE_JOURNAL.md`. No longer a position to monitor. |
| ~~**AMZN**~~ | ~~$252.72 (0.05 fractional sh, $12.64)~~ | **✅ CLOSED — sold 0.05 sh @ $248.17** | **-1.80%** | ~$246–249 (moot now) | — (closed) | Stopped out, not a T1 exit | Sold inside the stop range, same session filled AND same day as PSE's BPI/BLOOM stop-outs. Realized loss ≈ -$0.23 gross. Capital redeployed same-session into PLTR. Full detail in `TRADE_JOURNAL.md`. |
| ~~**PLTR**~~ | ~~$171.13 (0.07 fractional sh, $11.98)~~ | **✅ CLOSED 2026-10-13 — sold 0.07 sh @ $210.2166, full T1 exit** | **+22.84%** | ~$161–165 (moot now) | — (closed) | Full T1 exit executed as planned | Sold per this account's T1-only full-exit rule ("trader not investor") — same as INTC and now PLTR, the plan stated days ahead was executed almost exactly. Realized gain ≈ +$2.74 gross. Full detail in `TRADE_JOURNAL.md`. No longer a position to monitor. |
| ~~**NBIS**~~ | ~~$214.20 (0.05 fractional sh, $10.71)~~ | **✅ CLOSED 2026-10-15 — sold 0.05 sh @ $187.00** | **-12.70%** | ~$196–205 (moot now) | — (closed) | Stopped out, not a T1 exit | **Sold below the stated $196-205 stop zone — a real gap-through/slippage, not a clean execution at the planned level.** Realized loss ≈ -$1.36 gross. No longer a position to monitor. |
| ~~**HOOD**~~ | ~~$105.96 (0.1 fractional sh, $10.60)~~ | **✅ CLOSED 2026-10-15 — sold 0.1 sh @ $96.33** | **-9.09%** | ~$99–102 (moot now) | — (closed) | Stopped out, not a T1 exit | **Sold below the stated $99-102 stop zone — a real gap-through, same pattern as NBIS yesterday.** Realized loss ≈ -$0.96 gross. No longer a position to monitor. |
| ~~**MSFT**~~ | ~~$493.81 (0.03 fractional sh, $14.81, real fill, 2026-09-21)~~ | **✅ CLOSED 2026-10-15 — sold 0.03 sh @ $541.59, full T1 exit** | **+9.68%** | ~$477–482 (moot now) | — (closed) | Full T1 exit executed as planned | Sold within the stated $540-554 T1 zone, same rule as INTC and PLTR before it. Realized gain ≈ +$1.43 gross. No longer a position to monitor. |
| ~~**TSM**~~ | ~~$411.35 (0.06 fractional sh, $24.68, real fill, 2026-10-15)~~ | **✅ CLOSED 2026-11-04 — sold 0.06 sh @ $404.00** | **-1.79%** | ~$403–409 (moot now) | — (closed) | Stopped out, not a T1 exit | Price breached below the $403-409 stop zone on confirmed close 2026-10-30 and again 2026-11-02, but recovered back into the zone by the time this sell actually executed — a late exit (several sessions after the first breach) that happened to land at a better price than the last confirmed close anyway. Realized loss ≈ -$0.44 gross. No longer a position to monitor. |
| ~~**MRVL**~~ | ~~$224.00 (0.048 fractional sh, $10.75, real fill, 2026-10-22)~~ | **✅ CLOSED 2026-11-04 — sold 0.048 sh @ $169.13** | **-24.50%** | ~$200–208 (moot now) | — (closed) | Stopped out, not a T1 exit — missed T1 exit earlier made this far worse | **Sold well below the stated $200-208 stop zone** — breached on confirmed close 2026-10-30, deepened through 11-02, execution finally landed 11-04, a real multi-session lag. This was +8.74% unrealized at the T1 touch on 10/27-28, when the exit was missed ("forgot") — the subsequent round-trip to -24.50% realized is the direct, now-booked cost of that lag. Realized loss ≈ -$2.63 gross. No longer a position to monitor. |
| ~~**AMD**~~ | ~~$488.19 (0.023 fractional sh, $11.23, real fill, 2026-11-04)~~ | **✅ CLOSED 2026-11-06 — sold 0.023 sh @ $437.85** | **-10.31%** | ~$444–456 (moot now) | — (closed) | Stopped out, not a T1 exit | **Sold below the stated $444-456 stop zone — a real gap-through, same pattern as NBIS/HOOD/MRVL's exits.** A fast round trip: filled 11-04 at $488.19, ran to ~$517-518 intraday the same day, then reversed hard through its own stop two sessions later. Realized loss ≈ -$1.16 gross. No longer a position to monitor. |

## Fundamental Catalysts

**Trigger: typing "us_catalyst"** means research fresh news/earnings
for every name in Current Holdings and the Summary table (or add
coverage for a name not yet listed) — update this section, the
Catalyst columns in both tables, and re-derive the conviction ranking
if anything material changed.

**Standing rule, added after a real gap was caught 2026-09-10 (MU's
first review skipped it): every single-name review gets a catalyst
check, not just names that get added.** A rejection logged without
researching *why* the stock actually moved is an incomplete review —
MU's rejection read very differently once the real catalyst (a
genuine AI-memory earnings supercycle, not speculative froth) was
factored in, even though the technical verdict didn't change. Do this
before finishing any review, added or rejected, not as a follow-up
only when asked.

**AMZN** (added 2026-09-11): Q3 2026 guidance is real and strong —
$197-202B revenue guided (+9-12% YoY), operating income guided
$22.5-26.5B vs. $17.4B a year ago. Consensus "Strong Buy" (49 of 57
analysts), average target $327.38 (~27% above current price), Street-
high $405. Ongoing layoffs are being framed as a deliberate AI-capex
reallocation (~$220B planned for 2026 against ~$775.7B trailing
revenue), not a distress signal — worth some skepticism on the ROI
debate that framing invites, but not a reason to read the layoffs as
bearish on their own. An FTC lawsuit over ad pricing knocked the stock
down to $259.77 on Sept 1 — real legal risk, not fully resolved, but
the stock has already traded back above that level, so it isn't
currently the dominant story. Next earnings ~Oct 22-29 (sources
disagree by about a week) — either way, outside a T1-only holding
window.

**MSFT** (added 2026-09-11): Genuinely fresh, not a rehash of the old
"AI capex" story — Azure growth hit 43% with annualized revenue above
$100B, backlog surged 84% to $678B, and Microsoft began disclosing
Azure revenue as its own line item for the first time (a real
transparency signal, not just a marketing claim). Analysts responded
by raising the target to $600 from $500. Real background risk, same
flavor as AMZN's: $50B+ quarterly capex and a revised ~$175B 2026
CapEx outlook have investors debating AI-spend ROI — a genuine, live
concern, not dismissed here. Notably the stock is up only +4.26% YTD
despite all this — one headline framed it as "gone nowhere in 2026,"
which cuts both ways: either the market isn't buying the Azure story
yet, or the re-rating hasn't happened yet and this is the
underappreciated setup. Next earnings ~Oct 27-28 — 6+ weeks out,
outside T1 horizon.

*(Populate further as names are added. Same practice as PSE: research
real news/earnings for every position AND watchlist candidate, not
just the losers — a good chart with weak fundamentals underneath, or
vice versa, changes real conviction even when the technical read
stays the same.)*

## Reviewed but NOT added (for reference — not maintained further)

- **BE (Bloom Energy)** (2026-09-11, $258.49 MarketScreener close /
  $267.90 stockmarketwatch intraday) — **RSI-overbought + stacked
  near-term event risk, not an extension-magnitude reject like MU/LITE.**
  Above every meaningful MA (MA20 $224.77, MA50 $226.87, MA100 $251.44)
  but RSI9 = **72.94**, RSI14 = 65.43 — fails the screen's own
  not-yet-extended bar, same reason ION got excluded on the PSE side
  the same day. Ran from $206 (Aug 31) to $252.87 (Sep 4) — ~23% in
  days — then further to today's price, on real news: **S&P 500
  inclusion effective Monday, September 21** (UBS raised target to
  $325, Clear Street to $330), the actual driver of the move. This is
  exactly the "near-term dated event that could land before T1" risk
  this project flags for a T1-only trade — index-inclusion runs often
  see a sell-the-news effect once funds finish front-running the
  actual date. Stacked on top: a **securities class-action lawsuit
  deadline September 28** — already caused a real -3.5% single-day
  drop when investors first weighed the legal notice. Underlying
  fundamentals are genuinely strong (Q2 revenue +166% YoY to $1.065B,
  $20B backlog, AI data-center demand) — not a hollow move, but that
  doesn't change the entry-timing math. Worth revisiting only if it
  gives back a meaningful chunk of the move and RSI resets.

- **MU (Micron Technology)** (2026-09-10, $1,027.77) — **extreme
  extension risk, a different category from a standard reject.** Daily
  chart alone looks like a normal pullback-and-reclaim (above every
  daily MA, RSI 60.6 moderate). Weekly MA200 is $207.07 — price is
  currently **~5x (396%) above its own 4-year weekly average**, even
  after a real ~30-35% correction already happened (peak ~$1,200 in
  Jul, low ~$800, now recovering). 52-week range $131.56–$1,255 —
  roughly a 9x move in under two years. Unlike a FGEN-style single-
  session gap (an easy reject), this move shows genuine time and
  structure — which makes it more tempting, not less, but the sheer
  **magnitude** means even a pullback to the daily MA20/50 cluster
  would still leave price ~55% above the weekly MA200 — a standard
  stop-loss doesn't meaningfully protect against a real air-pocket at
  this scale. Rejected on extension magnitude, not chart shape.
  **Catalyst (researched after the user flagged this review was
  missing one): genuinely real, not speculative froth.** Q3 FY2026
  revenue $41.46B (+74% YoY), gross margin 84.9%, EPS $25.11 (+13x
  YoY) — a massive beat. Riding a real AI-memory supercycle: 24% DRAM
  / 15% NAND market share, HBM demand structurally supply-constrained
  "well beyond calendar 2026," $100B in customer commitments already
  booked. **Specific dated catalyst ahead: Q4 FY2026 earnings Sept 30**,
  consensus expecting ~$50.8B revenue (+350% YoY) — an extraordinarily
  high bar that cuts both ways: a beat could extend the run, but
  merely-good-not-extraordinary results against expectations that
  lofty is exactly the setup for a sharp sell-the-news reversal,
  independent of whether the business itself stays strong. **Revised
  framing: not speculative like FGEN, a genuinely great business — but
  "good company" and "good entry point right now" are different
  questions, and the extension math doesn't change regardless of how
  real the fundamentals are.** Worth revisiting on a deeper pullback,
  or specifically around the Sept 30 print for the volatility it'll
  bring either direction — not a standard entry today.

- **MSTR (Strategy Inc)** (2026-09-10, $132.70) — **active breakdown,
  not a pullback.** Weekly price below both weekly MA200 ($162.60,
  -18.4%) and MA50 ($158.31) — only above the short-term MA20/EMA10.
  Chart shows a classic boom-bust pattern: a massive parabolic spike
  to ~$400 (2025) followed by a ~65-70% crash, with only a recent,
  tentative stabilization attempt. Today's action is that attempt
  failing, not a buy signal — daily candle opened near the high
  ($141.82), closed near the low ($132.70), -2.80% daily / -7.07%
  weekly, closing at/near lows on both timeframes simultaneously.
  **Catalyst: confirmed this is Bitcoin-driven, not company-specific.**
  MSTR holds ~845,050 BTC (avg cost ~$75,412/coin) and is "the largest
  listed bitcoin treasury on earth" — stock performance tracks
  Bitcoin's price directly, not operating earnings. Even bullish
  analysts are trimming: Bernstein cut its target from $450 to $350
  while keeping Outperform — a real signal of growing caution, not
  just noise. Trading this would effectively be a short-term Bitcoin
  bet, a different risk category from the other names reviewed today.
  Rejected on both chart (active breakdown) and catalyst (confirmed
  the decline is real, not an overreaction).

- **ORCL (Oracle Corp)** (2026-09-10, $161.63) — **rejected, and not
  just technically.** Weekly chart shows a real crash pattern, not a
  pullback: price spiked to a 52-week high of $345.72, then fell
  **~53%** to current levels — above weekly MA200 (+8% only) but
  **below weekly MA50** (-11.3%). Daily price is even below daily
  MA200 ($168.18) despite sitting above the shorter MA20/50/EMA10 — a
  recent bounce within still-damaged longer-term structure, the same
  shape as MSTR's boom-bust, not INTC/TSM/NVDA's genuine trend-pullback
  character. **Critical catalyst finding: Oracle's earnings were TODAY
  (2026-09-10), and the reaction is already negative** — the company
  announced another **$40B in debt/equity**, capex +162% to $55.7B,
  and **-$23.7B in free cash flow**, reportedly sending shares down
  **10% after-hours**. This explains the whole pattern: a genuinely
  massive AI/cloud backlog ($638B, OCI +93%) drove the original spike,
  and growing market alarm about the debt/capex/FCF burden needed to
  fund it explains the crash since — today's fresh raise just added to
  it. **Rejected doubly: the chart alone doesn't qualify, and today's
  earnings reaction means any entry zone drawn from this chart is
  about to be stale — a real risk of the stock gapping through a stop
  at tomorrow's open.** Textbook case for why the near-term-event
  check in this account's workflow exists.

- **SPCX (SpaceX Exploration Technologies Corp)** (2026-09-10, $147.55)
  — **rejected for a different reason than any other name today: an
  active, recurring unlock overhang, not weak fundamentals or a bad
  chart shape.** IPO'd June 11-12, 2026 (largest IPO in history, priced
  $135, closed first day $161 +19.3%) — only ~3 months of trading
  history, which is why MA200 and weekly RSI/MACD/ATR are all blank on
  this chart; there isn't enough history yet to evaluate a real trend.
  **A staggered insider lockup unlock schedule has a tranche landing
  right around today (Sept 10, ~7% of eligible shares)** — almost
  certainly connected to today's real -3.86% decline. More unlocks
  continue through the full lockup expiration on **Dec 8, 2026**
  (Musk's 6.4B shares stay locked until June 2027) — an ongoing,
  recurring supply-overhang risk, not a one-time event already priced
  in. **Fundamentals are genuinely excellent**: Q2 2026 revenue +92%
  YoY (~$4.1B→~$7.9B) — this isn't a bad-company rejection. Next
  earnings Nov 5. Worth revisiting once the staggered unlocks conclude
  or settle into a predictable pattern — not a fit for a quick T1
  trade right now given the recurring event risk.

- **LITE (Lumentum Holdings)** (2026-09-10, $988.98) — **extreme
  extension risk, same category as MU, not a standard reject.** Weekly
  MA200 is $202.43 — price is **~389% above its own 4-year weekly
  average**, nearly matching MU's 396%, the most extended chart
  reviewed apart from MU itself. This week's candle alone is +12.22%;
  years of relative flatness (2021-2024) followed by a near-vertical
  parabolic move starting 2025-2026. 52-week range $144.52–$1,085.68 —
  roughly a 7.5x move in a year. **Catalyst is genuinely real, same
  story as MU**: 140% YTD rally driven by real AI-optical
  infrastructure demand, Deutsche Bank initiated Buy coverage Aug 31,
  FY2026 revenue guidance raised ($2.92B→$2.98B) and EPS estimate
  raised ($4.45→$5.00) — not speculative froth. **Rejected on the same
  grounds as MU: a great business doesn't change the extension math.**
  Applying the discipline consistently rather than making an exception
  because the story sounds good — the air-pocket risk at this
  magnitude exists independent of fundamental quality.
- **SNDK (Sandisk), AAPL, TSLA, AVGO, SKHY** (2026-09-11, screened via
  us_volume but never written to permanent record until now —
  corrected 2026-09-15 after the same names resurfaced): **SNDK** —
  +568% YTD, beta 3.87, a real negative catalyst (DeepSeek architecture
  cutting AI hardware demand) — extreme extension, same MU/LITE
  category, reject. **AAPL** — ~96% of its all-time high, no pullback
  offered — chase risk. **TSLA** — ~27% below its ATH but YTD -18.74%,
  no clean bullish technical read at screening time — mixed, not
  rejected outright but no case either. **AVGO** — -27% off its recent
  high, -14.8% over the trailing month — ambiguous without a real
  chart, could be a healthy pullback or a breakdown, ATH proximity
  alone can't tell. **SKHY** — foreign OTC ADR, thin, couldn't get a
  reliable fetch — lower priority regardless.
- **BDRX (Biodexa Pharmaceuticals)** (2026-09-15, $2.20, +97.8% today
  on 17.2M volume) — an unproven single-day speculative spike, the
  same FGEN-style caution already established in this project: no
  chart structure or time behind the move to evaluate, not a pullback
  candidate by definition regardless of what's driving it. Reject
  without needing further technical work.
- **CRCL (Circle Internet Group)** (2026-09-15, $97.42, +2.15% today)
  — 52-week high $298.99 (Jun 2025), low $49.90 (Feb 2026) — **down
  ~67% from its peak**, a catastrophic decline, not a healthy pullback
  in an established trend. Q2 2026 earnings missed (revenue $701.32M
  vs. $744.8M estimate). Retail forum commentary mentions a "cup with
  handle" pattern and a golden cross — noted but not weighted, per
  this project's "never trust a snippet's own summary" discipline;
  that's sentiment, not a verified chart read. Closer to BLOOM's
  profile on the PSE side (early-stage speculative recovery off a
  massive decline) than a clean trend-pullback candidate. Not rejected
  outright — genuinely worth a real daily+weekly chart if there's
  interest — but not added off this screen alone.
- **ASML (ASML Holding)** — **RESOLVED 2026-10-27, real daily+weekly
  chart posted, the 2026-09-15 data-quality flag is now moot.**
  Genuine semiconductor-equipment leader, real strength behind the
  move: Q3 2026 earnings (Oct 14) hit record sales (€11.66B) and net
  income (€4.96B), guidance raised for 2026 to €44-45B, and management
  said AI-driven tool demand will outrun supply into 2027-2028 with
  customers already asking about 2029-2030 orders
  ([stockalarm](https://pro.stockalarm.io/news/asml-reports-q3-profit-of-496b-raises-2026-sales-outlook-amid-strong-ai-demand-eacee359),
  [capitalbrief](https://www.capitalbrief.com/briefing/asml-lifts-2026-guidance-as-strong-ai-demand-boosts-orders-1671792f-c5a6-4559-aed9-6806a1fa3a27/)).
  The chart itself (1D, $1590.90, +1.22%): price has pulled back hard
  off a recent ~$2000 high — a genuine ~20% retracement, not a one-day
  move — and is now sitting almost exactly ON daily MA200 ($1589.97,
  a 0.06% confluence) having broken below daily MA20 ($1723.29)/MA50
  ($1717.67)/EMA10 ($1637.83). Daily RSI14 37.99 (soft, not extreme),
  ATR14 $54.82. This reads as valuation/extension unwind after a real
  60-70%+ YTD run into the print, not business deterioration — a
  narrow revenue miss plus already-rich pricing (~42-53x P/E
  depending on source) triggered the reset, consistent with Axelrod
  Research's own framing of a "bookings air pocket" risk at this
  valuation
  ([itiger](https://www.itiger.com/hans/news/2553323772)). **Weekly
  chart confirms the longer-term trend is fully intact, not broken**:
  weekly MA200 $956.21 (price +66% above it), weekly MA50 $1513.70
  (price still +5.1% above it), weekly RSI14 46.88 (neutral). This is
  a real pullback-to-support inside an established trend, same
  category as ICT/OGP were — but **the R:R doesn't clear this file's
  bar**: entry zone $1585-1600 (the live MA200/VWAP confluence), stop
  ~$1500-1510 (1.5x ATR14 below the zone, confluence with weekly
  MA50), and the nearest *realistic* target — reclaiming the daily
  MA20/MA50 cluster (~$1718-1723) — gives only ~1.5:1 R:R. The only
  way to reach ~2.5:1+ is targeting the old ~$2000 high as T1
  (~4.7:1), but that's a multi-month hold incompatible with this
  account's full-exit-at-T1 "trader not investor" rule, not a
  realistic near-term target. **Verdict: reviewed, chart-confirmed,
  genuinely the cleanest setup in recent batches — but not added,
  R:R at the achievable target falls short.** Worth a second look only
  if the achievable-target math changes (deeper pullback without the
  near target moving, or a reconsidered exit framework) — not a
  one-time reject.
- **CRWD (CrowdStrike)** (2026-09-16, $242.49, +3.02%) — sitting right
  at its own 52-week/all-time high ($239.37, set just 2 days earlier)
  — a breakout day, not a pullback. No entry margin. Reject for now,
  same reasoning applied to DELL/ACR/ION elsewhere in this file.
- **JPM (JPMorgan Chase)** (2026-09-16, $352.49, +0.67%) — only ~3.8%
  below its all-time high ($366.50, Aug 2026). Extended, no real
  pullback offered. Reject.
- **COIN (Coinbase Global)** (2026-09-16) — **real, negative catalyst,
  not just a pullback**: the Senate rejected the Digital Asset Market
  CLARITY Act (49-50, 50-49 votes), a genuine regulatory setback that
  drove a real intraday decline; separately, Coinbase moved eight
  trading pairs to limit-only status Sept 15 as a liquidity
  consolidation move. **Data-quality note**: the volume list showed
  -10.1% today, a direct fetch showed +9.24% — likely a partial
  intraday bounce off the regulatory-driven drop, but the exact number
  isn't trustworthy either way. Already ~61% below its all-time high
  ($444.65, Jul 2025) — this reads as a longer decline getting hit
  with fresh bad news, not a healthy pullback in an uptrend. Reject on
  both technical and fundamental grounds.
- **PLTR (Palantir), HOOD (Robinhood)** (2026-09-16) — **RESOLVED,
  both promoted to the Summary table (ranks 10-11)** after real
  daily+weekly chart review: both show a clean weekly structure (no
  overhang) and a live daily-level entry, backed by real catalysts
  (UBS/Phillip/DA Davidson target raises for PLTR; a fresh platform-
  assets beat plus analyst upgrades for HOOD, though HOOD carries a
  real fundamentals-driven decline earlier in 2026 worth remembering).
  See the Summary table for full entry/stop/target detail.
