# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T14:35:00+11:00`
- **Published (Sydney):** `2026-12-21T14:27:12.480510+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `b922b49fe750f06a7e3178360eb996aeb1ee0bac3eeb7ba3f033e413309401a7`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1435.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 61.02 | **60.09** | 49.5 / 60.5 / 69.5 | +0.0 MW | -100.0 MW |
| **QLD1** | 40.04 | **38.89** | 25.3 / 39.2 / 51.7 | +0.0 MW | -100.0 MW |
| **SA1** | -4.22 | **50.85** | 7.7 / 45.7 / 106.1 | +0.0 MW | -100.0 MW |
| **TAS1** | 55.65 | **57.29** | 46.6 / 56.9 / 69.1 | +0.0 MW | -100.0 MW |
| **VIC1** | 52.09 | **56.95** | 45.5 / 56.0 / 71.5 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3359` (`v3`: 825 · `v4`: 1516 · `v5`: 1018)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,384,065.72` vs AEMO Baseline `A$1,132,175.03` (**+251,890.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,360,015.96` vs AEMO Baseline `A$1,108,348.51` (**+251,667.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,365.40` vs AEMO Baseline `A$43,167.98` (**-5,802.58**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,396,477.94` (`475.0 MWh`) vs AEMO Baseline `A$1,139,653.07` (`271.9 MWh`) (**+256,824.87**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.83 | 10.67 | -28.1% |
| QLD1 | 12.76 | 9.41 | -26.3% |
| SA1 | 34.36 | 28.79 | -16.2% |
| TAS1 | 14.84 | 11.53 | -22.3% |
| VIC1 | 15.74 | 12.06 | -23.4% |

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
