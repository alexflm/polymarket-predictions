# Strategy Analysis — What Actually Works on Polymarket

## Executive Summary

The current prompt strategy (follow smart wallet consensus to resolution) has a fundamental flaw:
**it bets on resolution outcomes in high-variance categories (Sports) where even the best wallets only win 73-80%.**

Meanwhile, the data shows two much stronger edges:
1. **Calibration mispricing in Economics/Politics** — markets are systematically wrong by 5-15%
2. **Moderate scalpers make 110% of their PnL from trading, not resolution** — the real alpha is in buying underpriced tokens and selling before resolution

---

## Key Finding 1: Resolver vs Moderate Scalper PnL Sources

| Type | Total PnL | Trading PnL | Resolution PnL | Trading % of PnL | ROI |
|---|---|---|---|---|---|
| Resolver | $1,165k | $286k (24.6%) | $879k (75.4%) | 24.6% | 1.97% |
| Moderate Scalper | $1,016k | $1,120k (110.3%) | -$104k | 110.3% | 2.47% |

**Moderate scalpers actually LOSE money on resolution** (-$104k) — they make ALL their money from trading (buying low, selling higher before resolution). Their ROI is higher (2.47% vs 1.97%).

**Resolvers** make 75% of PnL from resolution — they hold to the end and collect when right.

**Implication**: The current prompt treats both groups as "agreeing on an outcome", but they have completely different strategies. Following moderate scalpers into resolution bets is using their signal backwards — they profit by exiting BEFORE resolution.

## Key Finding 2: Category Calibration Is Not Equal

### Sports — Well-Calibrated, No Edge
Sports markets are extremely well-calibrated (edge < ±1.5% at every price bucket). A token priced at $0.585 (Pistons) actually wins ~58.5% of the time. **There is no systematic mispricing to exploit.**

Smart wallets in Sports: 73% win rate for resolvers, 78.9% for moderate scalpers. Moderate scalpers make $6.71/market avg, but it comes from TRADING, not prediction accuracy.

### Economics — MASSIVE Mispricing (Favorite Side)
| Price Bucket | Implied % | Actual Win % | Edge |
|---|---|---|---|
| $0.575 | 57.5% | 65.5% | **+8.0%** |
| $0.60 | 60% | 70.3% | **+10.3%** |
| $0.625 | 62.5% | 70.8% | **+8.3%** |
| $0.65 | 65% | 71.2% | **+6.2%** |
| $0.70 | 70% | 83.2% | **+13.2%** |
| $0.80 | 80% | 89.1% | **+9.1%** |
| $0.825 | 82.5% | 93.2% | **+10.7%** |

Economics favorites (tokens priced $0.55-$0.90) win **5-13% more often** than the price implies. This is massive, persistent alpha.

Key series with highest edge: FOMC (90.1% actual at avg ~72.5% implied), GDP Quarterly (86.1%), Bank of Japan, US Inflation.

### Politics — Strong Mispricing Above $0.55
| Price Bucket | Implied % | Actual Win % | Edge |
|---|---|---|---|
| $0.55 | 55% | 75.3% | **+20.3%** |
| $0.60 | 60% | 75.6% | **+15.6%** |
| $0.625 | 62.5% | 81.1% | **+18.6%** |
| $0.65 | 65% | 83.1% | **+18.1%** |
| $0.675 | 67.5% | 80.0% | **+12.5%** |

Politics favorites above $0.55 are dramatically underpriced. However, this has a specific pattern — the edge collapses at $0.70-$0.75, possibly due to long-running "will X happen by date" markets that hover there for a long time.

### Crypto — Nearly Perfectly Calibrated
Edge in Crypto ranges from -0.7% to +1.0%. No systematic mispricing. The market is efficient.

### Culture — Mild Favorite Bias
Edge of +1-2% on favorites ($0.75+). Not enough to build a strategy around.

## Key Finding 3: The "Smart Wallet Count" Signal Is Misleading

Having 116 smart wallets on Pistons didn't prevent a loss. The problem:
- Smart wallets in Sports are mostly moderate scalpers (109/116 on Pistons)
- Moderate scalpers don't hold to resolution — they've already sold by the time the game happens
- Their "position" in wallet_positions is a historical aggregate, not current intent

**The signal we're reading (who HOLDS tokens) is not the signal we think it is (who BELIEVES in the outcome).**

## Key Finding 4: Timing Matters

Average return by hour shows:
- **Economics**: Best returns at 10-11 UTC (1.0-1.2%), before US markets open. Worst at 20-22 UTC.
- **Politics**: Best returns at 6-8 UTC (1.3-1.5%), during European morning. Edge diminishes during US peak hours.
- **Sports**: Relatively flat (0.1-0.4%), no strong time edge.
- **Crypto**: Best at 14-17 UTC (0.15-0.22%), during US session overlap.

---

## Proposed New Strategy

### Strategy A: "Calibration Edge" (Primary)

**Target**: Economics and Politics markets where the favorite token is priced $0.55-$0.85.

**Thesis**: These categories are systematically mispriced by 5-15%. Buy the favorite, hold to resolution.

**Filters**:
1. Category: Economics or Politics
2. Token price: $0.55-$0.85 (sweet spot of mispricing)
3. Resolution window: 1-48 hours (extend from 12h to capture more Economics events)
4. Liquidity >= $5,000
5. Volume >= $1,000 (24h)
6. Smart wallet agreement: ≥3 strict-filter wallets on same side (confirms direction)

**Expected edge**: 5-15% above implied probability. At $0.70 entry in Economics, actual win rate ~83% vs 70% implied → expected value = 0.83 × $0.30 - 0.17 × $0.70 = $0.13 per dollar (18.6% EV).

### Strategy B: "Slow Scalp" (Secondary)

**Target**: Any category. Find tokens where smart money is actively accumulating (not just holding historical positions).

**Thesis**: Follow moderate scalpers' ENTRY signal, but plan to EXIT before resolution, capturing 5-15% price movement.

**Filters**:
1. `smart_money_flow.divergence_24h` positive AND strong (smart money buying, crowd selling)
2. Recent 24h buy volume from smart wallets > sell volume
3. Price not near extremes (0.20-0.80)
4. Liquidity >= $10,000 (need to exit)
5. Time to resolution: 6-72 hours (need enough time for price to move)

**Exit rule**: Sell when price rises 5-15% from entry, or 2 hours before resolution, whichever comes first. Do NOT hold to resolution.

### Strategy C: "Deep Resolution" (Tertiary)

**Target**: Economics/Politics markets with strong resolver presence.

**Thesis**: When resolvers (resolution_ratio ≥ 0.8) specifically are concentrated on one side, they're expressing a strong belief about the actual outcome. Their Sports win rate is 82% and they make $104/market avg in Sports.

**Filters**:
1. ≥5 resolver wallets on same side (resolver_count, not total smart wallets)
2. Category: Economics, Politics, or Culture (where edge exists)
3. Token price: $0.55-$0.85
4. Resolution within 24 hours

### What to STOP Doing

1. **Stop betting Sports moneylines to resolution.** Edge is <1%, variance is high. 116 smart wallets doesn't help when they're all moderate scalpers who already sold.
2. **Stop treating moderate scalper positions as directional bets.** Their positions are trading artifacts, not conviction signals.
3. **Stop using the 1-12 hour resolution window for Sports.** Games are too random that close to start.
4. **Stop requiring 3+ smart wallets for all categories.** In Economics, calibration mispricing alone is a sufficient signal.

### What to START Doing

1. **Use calibration_stats as a primary signal.** If the category+series has a track record of 80% actual win rate at 65% implied price, that's a better signal than wallet count.
2. **Separate trading PnL from resolution PnL when evaluating wallets.** A wallet with $100k trading PnL and -$5k resolution PnL is a scalper, not an oracle.
3. **Track price movement after entry, not just resolution.** If we enter at $0.60 and it moves to $0.70, that's a 16.7% gain we can take — don't wait for resolution.
4. **Extend resolution window to 48-72 hours for Economics/Politics.** These events are predictable further out.

---

## Expected Impact

| Metric | Current Strategy | Proposed Strategy |
|---|---|---|
| Win Rate | ~50% (4/8 on last run) | 75-85% (calibration-backed) |
| Avg Profit per Win | +20% | +15-25% |
| Avg Loss | -100% (hold to zero) | -50% (exit rules) or -100% (resolution) |
| Expected ROI | -41% | +10-25% |
| Markets per Run | 3-8 | 5-15 (wider window) |
| Category Mix | 60% Sports | 60% Economics/Politics |
