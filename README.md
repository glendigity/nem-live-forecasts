# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T08:30:00+11:00`
- **Published (Sydney):** `2026-12-21T08:22:20.284178+11:00` (**`+160s`** before interval start)
- **SHA-256 Digest:** `d6f058a37fe36c2c65a001ef304016ae0db23bebd84cd1054cb764f20001f34e`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-0830.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 48.06 | **54.42** | 45.4 / 53.4 / 66.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 23.35 | **25.46** | 15.6 / 24.7 / 37.6 | -100.0 MW | +0.0 MW |
| **SA1** | -4.61 | **7.25** | -4.2 / 5.7 / 23.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 26.66 | **19.52** | 5.7 / 19.6 / 33.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 25.03 | **18.79** | 8.8 / 18.9 / 28.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3289` (`v3`: 825 · `v4`: 1516 · `v5`: 948)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,387,233.25` vs AEMO Baseline `A$1,129,893.33` (**+257,339.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,363,729.74` vs AEMO Baseline `A$1,106,449.72` (**+257,280.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,979.31` vs AEMO Baseline `A$42,756.67` (**-5,777.36**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,390,838.46` (`80.9 MWh`) vs AEMO Baseline `A$1,143,124.73` (`202.3 MWh`) (**+247,713.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.77 | 10.52 | -28.7% |
| QLD1 | 12.66 | 9.42 | -25.6% |
| SA1 | 34.62 | 29.12 | -15.9% |
| TAS1 | 14.88 | 11.59 | -22.1% |
| VIC1 | 15.85 | 12.20 | -23.1% |

---

## Independent Verification

Every 5-minute JSON receipt in `receipts/` is paired with a signed DigiCert RFC-3161 `.tsr` proof. Verify any interval offline:
```bash
openssl ts -reply -in receipts/YYYYMMDD/seal-YYYYMMDD-HHMM.tsr -text | grep -E 'Time stamp|Message data'
```

## Methodology

- **Public data only:** Uses strictly pre-gate-closure NEMWEB public feeds (`DispatchIS`, `DispatchSCADA`, `P5MIN`, `PredispatchIS`; unit-confidential constraint rows excluded).
- **Apples-to-apples benchmark:** Both strategies control an identical `100 MW / 200 MWh` battery (85% round-trip efficiency, `A$10/MWh` discharge wear, `A$1/MWh` slippage) with zero manual overrides.
- **Automated settlement:** Settled every 30 minutes against official `DispatchIS` actuals. Only strictly pre-outcome intervals count toward the scorecard.

## 30-Day Shadow-Mode Pilots

Interested in benchmarking **NEM PricePredict** against your incumbent autobidder on your own BESS or VPP asset specs? Email **glen.maisey@gmail.com**.
