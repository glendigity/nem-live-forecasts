# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T08:55:00+11:00`
- **Published (Sydney):** `2026-12-25T08:47:11.557228+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `f7ee7bea799b13d3fbae6710796b74aa9270211765c787005079c62ab536f02a`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0855.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 12.53 | **16.59** | 4.7 / 15.7 / 31.6 | +0.0 MW | +0.0 MW |
| **QLD1** | -3.00 | **-6.46** | -10.5 / -6.2 / -3.4 | +0.0 MW | +0.0 MW |
| **SA1** | -20.00 | **-27.08** | -52.2 / -23.8 / -12.5 | +0.0 MW | +0.0 MW |
| **TAS1** | -63.30 | **-45.63** | -61.3 / -47.1 / -26.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -60.00 | **-44.29** | -59.8 / -45.1 / -27.3 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4404` (`v3`: 825 · `v4`: 1516 · `v5`: 2063)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,892,069.89` vs AEMO Baseline `A$1,584,030.20` (**+308,039.69**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,859,548.49` vs AEMO Baseline `A$1,552,397.85` (**+307,150.64**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,775.70` vs AEMO Baseline `A$52,900.29` (**-6,124.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,906,379.61` (`332.5 MWh`) vs AEMO Baseline `A$1,604,991.25` (`315.3 MWh`) (**+301,388.36**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.19 | 9.77 | -25.9% |
| QLD1 | 11.37 | 8.46 | -25.7% |
| SA1 | 31.26 | 25.89 | -17.2% |
| TAS1 | 19.17 | 13.65 | -28.8% |
| VIC1 | 24.70 | 17.75 | -28.1% |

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
