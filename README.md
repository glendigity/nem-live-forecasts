# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T15:25:00+11:00`
- **Published (Sydney):** `2026-12-28T15:18:00.112025+11:00` (**`+120s`** before interval start)
- **SHA-256 Digest:** `4e753180ebed8018ef80a8cbf9b41ecab4ba2002911c1ac14fa40c4710d1f4f2`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-1525.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 97.61 | **96.94** | 86.4 / 97.2 / 106.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 92.53 | **92.15** | 82.0 / 92.1 / 102.8 | +0.0 MW | +0.0 MW |
| **SA1** | -294.59 | **-2.24** | -188.5 / -4.6 / 151.3 | +100.0 MW | -100.0 MW |
| **TAS1** | 44.89 | **71.50** | 44.1 / 71.1 / 100.4 | +0.0 MW | -100.0 MW |
| **VIC1** | 41.88 | **68.29** | 46.9 / 67.3 / 92.7 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5281` (`v3`: 825 · `v4`: 1516 · `v5`: 2940)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,120,088.63` vs AEMO Baseline `A$1,746,727.95` (**+373,360.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,081,517.48` vs AEMO Baseline `A$1,710,331.44` (**+371,186.04**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,435.21` vs AEMO Baseline `A$58,563.68` (**-7,128.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,122,946.41` (`428.5 MWh`) vs AEMO Baseline `A$1,763,541.45` (`517.5 MWh`) (**+359,404.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.39 | 9.37 | -24.4% |
| QLD1 | 10.50 | 7.89 | -24.9% |
| SA1 | 27.61 | 22.70 | -17.8% |
| TAS1 | 18.75 | 13.05 | -30.4% |
| VIC1 | 22.29 | 16.03 | -28.1% |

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
