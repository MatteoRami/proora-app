# PROORA V3.0 — Technical & Quantitative Audit Dossier (for Independent AI Review)

> **Purpose:** Self-contained, brutally honest engineering & quantitative dossier designed for independent red-team review by **ChatGPT** and **Gemini Chat**.
> **Live Web App (PWA):** https://matteorami.github.io/proora-app/
> **Live Machine-Readable Snapshot (`data.json`):** https://matteorami.github.io/proora-app/data.json
> **Operating Mode:** Strictly **`PAPER_ONLY`** (`live_trading_allowed: false`, `auto_promotion: false`, zero private keys, zero leverage, €0/month infrastructure on GitHub Actions + GitHub Pages).

---

## 1. System Architecture & Hard Safety Invariants

- **Language & Dependencies:** Pure Python 3.11+ standard library only (zero third-party runtime packages, zero paid APIs, zero LLM in execution path).
- **Persistence & Auditability:** ACID SQLite WAL (`ProoraStore`) with:
  - Native gap representation (`is_gap=1`, never fabricates missing prices).
  - Tamper-evident SHA-256 hash-chained append-only ledgers (`paper_ledger` and 4-pillar `global_paper_ledger`), verified on every backup/restore (`verify_integrity()`).
  - State persisted across stateless GitHub Actions runners via gzipped SQLite + SHA-256 manifest (`STATE.json`) on isolated branch `proora-v2-state` with compare-and-swap `--force-with-lease`.
- **Execution Causality & Accounting:**
  - Strictly causal signal generation at closed bar `t` → frozen `pending_weights` executed at bar `t+1` **OPEN** (zero look-ahead).
  - Intrabar drawdown computed on conservative `LOW` prices (catches flash-crash wicks).
  - Realistic asset-class transaction costs tested at **1×, 2×, and 3×** multipliers:
    - Crypto spot (Bitvavo EUR): `0.25%` fee/side + `0.08%` spread + `0.06%` base slippage + `0.05 × intraday_range`.
    - EUR UCITS ETFs/ETCs (Xetra): `0.10%` fee/side + `0.05%` spread + `0.03%` base slippage + `0.05 × intraday_range`.
    - EUR Money Market (`XEON.DE`): `0.04%` fee/side + `0.02%` spread + `0.01%` base slippage.
- **Schedule:** Twice daily on GitHub Actions (`07:35` and `19:35 UTC`, post-Xetra close), auto-publishing static PWA files + `data.json` + this brief to public repo `MatteoRami/proora-app` while keeping source code private.

---

## 2. Multi-Market Universe (4 Orthogonal EUR Pillars, 100% Free Public Feeds)

1. **Global Equities (Yahoo Finance public v8 daily chart, EUR Xetra):**
   - `VWCE.DE` (FTSE All-World UCITS EUR), `SXR8.DE` (S&P 500 UCITS EUR).
   - Benchmark bond ETF: `EUNA.DE` (Global Agg Bond EUR Hedged) for passive `60/40` comparison.
2. **Physical Gold (Yahoo Finance public v8, EUR Xetra):**
   - `4GLD.DE` (Xetra-Gold Physical ETC EUR).
3. **Liquid Spot Crypto (Bitvavo public `/v2/markets` + `/v2/ticker/24h` + `/v2/{market}/candles`):**
   - Dynamic Universe Scanner: scans all ~420 active EUR spot markets, excludes stablecoins (`USDC`, `USDT`, `EURC`, `DAI`, `PAXG`, etc.), filters `24h volume >= €2,000,000`, requires `>= 180` real daily bars; always retains Core `BTC-EUR` and `ETH-EUR`, up to `top_n = 6` candidates (currently: `BTC-EUR`, `ETH-EUR`, `HYPE-EUR`, `SOL-EUR`, `XRP-EUR`, `ADA-EUR`).
4. **EUR Safe Harbor (Yahoo Finance public v8, EUR Xetra):**
   - `XEON.DE` (EUR Overnight Rate €STR Money Market ETF): automatically receives 100% of unallocated capital.

---

## 3. Signal Logic, Allocation & Active Risk Profile (`Adaptive Gear`, Spot 1×)

### Per-Asset Causal Signals (using ONLY closed bars `<= t`)
- **Crypto (Asymmetric TSMOM 20D/60D):**
  - Entry: `r60 > max(4%, hurdle_r60 + 2%)` AND `r20 > 0` AND not `HIGH_VOL_STRESS`.
  - Hold (asymmetric hysteresis): `r60 > -2%` AND not `HIGH_VOL_STRESS`.
  - Score: `(r60 - hurdle_r60) / max(0.20, vol_30d)`.
  - Rank-retention hysteresis: `+25%` score bonus for incumbent held cryptos to prevent noisy rank-tie churn.
- **Equities (Dual Engine — Trend + Mean-Reversion Pullback):**
  - Engine A (Trend vs EUR hurdle): Entry `r60 > hurdle_r60 + 1.5%` & `r20 > -1%`; Hold `r60 > hurdle_r60 - 2%` outside stress.
  - Engine B (Mean-Reversion Pullback): Entry `RSI(14) <= 34` while `close >= EMA100 * 0.94` outside stress; Hold until `RSI(14) >= 58` or `close < EMA100 * 0.91`.
- **Gold (All-Weather Trend vs EUR hurdle):**
  - Entry `r60 > hurdle_r60 + 1.5%` & `r20 > -1%`; Hold `r60 > hurdle_r60 - 2%` outside stress.
- **Safety Stops & Volatility Stress:**
  - ATR trailing stop reference (`3.2× ATR` crypto, `2.8× ATR` ETFs) + regime classifier (`HIGH_VOL_STRESS` shuts down risky exposure immediately).

### Pillar-Level Correlation-Aware Risk Parity (`Adaptive Gear`, Spot 1×, Zero Leverage)
- Across genuinely orthogonal active pillars (`Crypto`, `Equities`, `Gold`): volatility budget divided by `sqrt(num_active_pillars)`.
- Within each correlated pillar (e.g. `VWCE + SXR8` or `BTC + SOL`): inverse-vol weights normalized linearly (`1 / N`, assuming high intra-pillar correlation so risk is never double-counted).
- **Hard Pillar Caps (`Adaptive Gear`):**
  - Target Portfolio Volatility: **`36%`** (annualized)
  - Crypto: max **`85%`** total, max **`40%`** per single coin, up to **Top-3** leaders
  - Global Equities: max **`80%`**
  - Physical Gold: max **`45%`**
  - Gross exposure capped strictly at **`100%`** (spot only, zero leverage, zero shorting); remainder automatically swept into **`XEON.DE`**.
- **Anti-Churn Execution Discipline:**
  - Routine entries/rebalances run every **5 trading days** with an **`8%`** weight deadband.
  - **Mandatory safety exits (`ESCI` when ineligible/stress) ALWAYS bypass cadence and deadband and execute immediately at the next bar's OPEN.**

---

## 4. Complete Empirical Results (Real Data `2020-12 → 2026-11`, Including Failed Experiments)

### A. Failed / Rejected Experiments (Preserved for Scientific Honesty)
1. **Legacy `1h` crypto strategies (Jan–Feb 2024):** All negative (`-5.5%` to `-39.0%`) due to turnover vs ~`0.8%` Bitvavo spot round-trip friction.
2. **V2 `4h` BTC-EUR Walk-Forward (24M `2024-12 → 2026-12`, 9 OOS folds):** `+1.73%` at 1× vs `-12.46%` B&H, but failed `2×` cost stress (`-2.44%`) and DSR (`0.20`) → **`NO_GO_RESEARCH`**.
3. **Winner-Chasing Walk-Forward (switching strategy every 180d on `1d`):** Underperformed fixed low-turnover TSMOM (`DSR 0.45`, higher DD) → **`NO_GO_RESEARCH`**.
4. **First Multi-Asset Prototype (before rank-hysteresis & pillar correlation fix):** Made `381` trades in 5Y, burned `€23.62` in friction, `22.6%` DD → fixed structurally by adding `+25%` rank hysteresis, weekly routine cadence, and intra-pillar linear vol budgeting.

### B. Core 2-Crypto Proof of Edge (`BTC-EUR + ETH-EUR 1d`, `vol_managed_trend`, 50% Exposure Cap)
- **5Y DEV (`2020-12 → 2025-11`):** `+73.16%` (1×), `+56.53%` (2×), `+37.56%` (3×), Max Intrabar DD `15.75%` (vs B&H `65.47%`), Sharpe `0.90`, DSR `0.75` → **`PAPER_FORWARD_CANDIDATE`**.
- **12M Sealed Final Holdout (`2025-12 → 2026-11`, opened once, bear market `-18.03%` B&H):** `+6.17%` (1×), `+4.37%` (2×), `+3.60%` (3×), Max Intrabar DD `6.18%`, Sharpe `0.58`, DSR `0.72` → **`PAPER_FORWARD_CANDIDATE`**.

### C. Global 4-Pillar Multi-Market Frontier (`2020-12-01 → 2026-11-30`, 6 Real Years)

| Risk Profile | 6Y Return (1×) | 6Y Return (2×) | CAGR (1×) | Max Intrabar DD | Sharpe | DSR | 12M Holdout (1× / DD) |
|---|---:|---:|---:|---:|---:|---:|---|
| **1. Defensive** (`vol 10%`, Cry 25%, Stk 45%) | `+63.3%` | `+46.5%` | `+8.4%` | `-16.3%` | `1.03` | `0.93` | `+19.0%` (`-6.7%`) |
| **2. Dynamic** (`vol 18%`, Cry 50%, Stk 70%) | `+70.0%` | — | `+9.2%` | `-25.6%` | `0.78` | `0.81` | `+20.4%` (`-9.4%`) |
| **3. Aggressive Controlled** (`vol 26%`, Cry 70%, Stk 80%) | `+114.1%` | — | `+13.4%` | `-29.8%` | `0.93` | `0.89` | `+26.3%` (`-11.4%`) |
| **4. High-Octane** (`vol 38%`, Cry 90% Top-3, Stk 60%) | `+198.5%` | `+119.1%` | `+19.8%` | `-33.8%` | `1.04` | `0.94` | `+17.1%` (`-12.4%`) |
| **5. Adaptive Gear (ACTIVE)** (`vol 36%`, Cry 85% Top-3, Stk 80%, Gld 45%) | **`+200.4%`** | **`+127.4%`** | **`+19.9%`** | **`-32.6%`** | **`1.15`** | **`0.96`** | **`+25.8%` (`-11.3%`)** |
| *Core-Only Survivorship-Free Check (BTC+ETH+ETFs, vol 38%)* | *`+171.2%`* | *`+127.0%`* | *`+17.9%`* | *`-32.3%`* | *`0.97`* | *`0.91`* | *Positive* |
| *Benchmark Passive 60/40 (`VWCE.DE` / `EUNA.DE`)* | `+61.2%` | — | `+8.2%` | `-16.9%` | `0.86` | — | `+9.4%` (`-5.1%`) |
| *Benchmark Risk-Free EUR (`XEON.DE`)* | `+10.9%` | — | `+1.7%` | `-1.2%` | — | — | `+2.0%` (`-0.1%`) |

### D. Rolling 2-Year DCA Simulations (`Adaptive Gear`, `€100/month`)
- `2021–2022` (worst crash): `€2,400 → €2,022` (`-15.8%`)
- `2022–2023`: `€2,400 → €2,836` (`+18.2%`)
- `2023–2024`: `€2,400 → €3,201` (`+33.4%`)
- `2024–2025`: `€2,400 → €2,952` (`+23.0%`)
- `2025–2026` (23M): `€2,300 → €2,809` (`+22.1%`)
- Full 6Y continuous (`72M × €100`): `€7,200 → €12,484` (`+73.4%` net on capital contributed).

---

## 5. Known Limitations & Honest Risks (Explicitly Declared)

1. **Dynamic Scanner Survivorship Bias:** Bitvavo's public API only lists *currently* active liquid EUR markets (`BTC, ETH, HYPE, SOL, XRP, ADA`). Historical backtests that include younger/surviving altcoins (`HYPE`, `SOL`) carry survivorship bias (explicitly quantified by comparing `+198.5%` Top-6 vs `+171.2%` Core-only BTC/ETH + ETFs).
2. **Retrospective vs Prospective Proof:** Even with a 5Y DEV / 12M Holdout split, historical performance does not guarantee future returns. A mandatory **90+ day live `PAPER_ONLY` forward track record** is now underway (`global-paper-main`, hash-chained in SQLite).
3. **Execution Simplifications:** Simulates `t+1 open` fills + linear/range slippage rather than L2 order-book depth; real ETF trading also incurs broker-specific custody/minimum order rules (small €100 allocations are fractional in PAPER simulation).
4. **Tax & Drag (Italy):** Italian capital gains tax (`26%` on ETFs/crypto, `12.5%` on eligible government bonds / partial `XEON` white-list) and stamp duty (`0.2%` IVAFE/bollo) are NOT deducted inside the pre-tax gross simulator.
5. **No Automatic Self-Modification:** `auto_promotion: false`. Strategy changes require explicit human review.

---

## 6. Questions for Independent Red-Team Review (ChatGPT / Gemini)

1. Where are the biggest **hidden statistical, execution, or macro-regime failure modes** in `Adaptive Gear` (`vol 36%`, 4 EUR pillars)?
2. Does switching from `Defensive (vol 10%)` to `Adaptive Gear (vol 36%)` after observing the 6-year frontier introduce **selection bias / post-hoc overfitting**, and how should the 90-day live PAPER track record be judged fairly?
3. For a real retail investor in Italy starting small (e.g. `€100/month`) vs scaling later (`€5k–€20k+`), what **broker, tax, and fractional-ETF execution bottlenecks** would break first if this ever left `PAPER_ONLY`?
4. What **single concrete improvement** (if any — without adding curve-fit complexity!) would materially improve robustness over the next 5 years?
