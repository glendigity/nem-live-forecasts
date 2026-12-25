# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T19:35:00+11:00`
- **Published (Sydney):** `2026-12-25T19:27:33.809205+11:00` (**`+147s`** before interval start)
- **SHA-256 Digest:** `46079840847d512b29569696b7686876398644cd80a707e6d89c9c551b1298a9`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1935.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 70.60 | **70.78** | 63.1 / 70.6 / 78.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 70.00 | **75.92** | 67.9 / 75.4 / 85.5 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-3.58** | -13.8 / -4.3 / 9.4 | -100.0 MW | -100.0 MW |
| **TAS1** | -7.58 | **-10.24** | -15.6 / -10.1 / -5.4 | -100.0 MW | -100.0 MW |
| **VIC1** | -8.01 | **-8.48** | -12.7 / -8.5 / -4.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4525` (`v3`: 825 · `v4`: 1516 · `v5`: 2184)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,905,612.23` vs AEMO Baseline `A$1,597,817.13` (**+307,795.11**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,872,516.81` vs AEMO Baseline `A$1,565,716.64` (**+306,800.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,804.11` vs AEMO Baseline `A$53,930.44` (**-6,126.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,931,333.83` (`861.7 MWh`) vs AEMO Baseline `A$1,624,452.15` (`730.2 MWh`) (**+306,881.67**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.17 | 9.84 | -25.2% |
| QLD1 | 11.16 | 8.33 | -25.4% |
| SA1 | 30.62 | 25.41 | -17.0% |
| TAS1 | 19.45 | 13.78 | -29.2% |
| VIC1 | 24.77 | 17.73 | -28.4% |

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
