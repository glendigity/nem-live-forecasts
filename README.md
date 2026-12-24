# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T12:15:00+11:00`
- **Published (Sydney):** `2026-12-24T12:07:12.955394+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `f8a06dc7adff9c3e39c552b60710bbfb75b677fc9d16b24fd9e4f58e19ce7585`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-1215.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 48.65 | **53.47** | 45.4 / 52.7 / 64.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 19.74 | **25.58** | 18.1 / 24.4 / 36.7 | -100.0 MW | +0.0 MW |
| **SA1** | -7.10 | **-7.38** | -12.4 / -7.4 / -2.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-9.62** | -15.0 / -9.4 / -5.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -12.11 | **-10.72** | -16.6 / -10.9 / -4.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4168` (`v3`: 825 · `v4`: 1516 · `v5`: 1827)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,857,383.52` vs AEMO Baseline `A$1,562,006.69` (**+295,376.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,826,134.21` vs AEMO Baseline `A$1,531,531.83` (**+294,602.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,701.81` vs AEMO Baseline `A$51,839.57` (**-6,137.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,873,157.15` (`581.0 MWh`) vs AEMO Baseline `A$1,582,221.53` (`297.4 MWh`) (**+290,935.63**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.56 | 9.98 | -26.4% |
| QLD1 | 11.60 | 8.65 | -25.5% |
| SA1 | 32.77 | 27.11 | -17.3% |
| TAS1 | 19.48 | 13.74 | -29.4% |
| VIC1 | 25.33 | 18.17 | -28.3% |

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
