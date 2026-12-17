# fin-vix-signal

Cross-asset volatility timing: applies a BTC EMA 9/21 bearish-cross signal to CBOE VIX call contracts.

**Status:** Pre-code research spike (2026-08-19, throwaway code, not pre-registered). Do not write the engine until Step 5 below passes.

## Before Writing Code (Run in Order)

Follow `fin-trading-engine/docs/QUANT_METHOD.md` — test the cheapest disqualifier first:

1. **Verify venue access (1 afternoon):** Confirm IBKR allows CBOE VIX option trading from Romania (EU) by placing one small manual trade.
2. **Validate with real option chains:** Pull historical VIX chains from CBOE or IBKR and check real bid/ask premiums at entry times against the spike's Black-Scholes ATM estimate (real premiums spike during stress).
3. **Pre-register:** Lock the hold period (10d or unfitted 21d default), IV threshold, and accept/reject criteria before seeing real-data results. Run 1 trial; no post-hoc tweaks.
4. **Run honest backtest:** Use real premiums with `scripts/quant_honesty.py` (`screen()`, `honesty()`, `--selftest`) and `scripts/backtest_overfit_analysis.py` (PBO/CSCV, Deflated Sharpe) copied from `fin-trading-engine`. Check median, drop-top-5%, and by-year results.
5. **Pass overfit gate:** N=1 trial when pre-registered properly (no Deflated Sharpe concern). Write the engine only after this passes.

## Spike Results (Throwaway, Not Pre-Registered)

Origin: `fin-trading-engine/results/spike_vix_calls_btc_signal_2026-08-19.md`. Earlier 85 perp-futures trials all failed `honesty()` (fees × implied leverage = 114% of gross), even though the BTC EMA 9/21 bearish-cross signal is structurally long-crash (corr -0.588 vs BTC). VIX calls fix costs (max loss = premium, 1x leverage, fee = 0.28% of risk).

- **Performance:** 50 trades (2015–2026), t=+1.64, mean +0.726R, 36% win rate.
- **Robustness:** Survives drop-top-5% (+0.255R without top 2 trades); beats random entry (15.2% of random runs score higher).
- **Signal source matters:** SPY's own EMA cross → VIX calls fails (-0.295R); SPY/QQQ puts also fail. Edge is in BTC timing.
- **Caveats:** Best hold was 10 days (t=+2.15, post-hoc). Edge disappears when IV-of-VIX > 1.00.

## Primary Risks

- **IV-of-VIX spikes during stress:** You buy expensive vol right when the signal fires (edge dies above IV 1.00 — validate first).
- **Low sample size:** 50 trades in 11 years is below the 63-trade power floor (may need 2012+ data or a forward test).
- **European-style settlement:** VIX options settle to SOQ, not the VIX index (index payoffs in the spike overstate returns).
- **Post-hoc hold period:** 10-day hold was chosen after seeing results; pre-register it or default to 21 days.

## Venue & Capital

- **Venue:** IBKR (CBOE-listed VIX contracts). EU/Romania retail access requires verification (Step 1).
- **Capital:** $100,000–$300,000 available (~$500 premium per 1-contract trade). Signal frequency (~4.2 trades/year), not capital, is the bottleneck.
