# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T09:30:00+11:00`
- **Published (Sydney):** `2026-12-24T09:22:13.810046+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `efb3d1d523fbed8815e07c54f003d6d877a9423b6a4054fa41594823cc9a73ff`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-0930.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 28.22 | **34.08** | 26.3 / 33.5 / 43.9 | -100.0 MW | +0.0 MW |
| **QLD1** | 26.75 | **33.56** | 24.4 / 32.8 / 45.4 | +0.0 MW | -100.0 MW |
| **SA1** | -8.00 | **-3.47** | -10.2 / -4.3 / 6.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -30.86 | **-22.78** | -37.1 / -25.6 / 1.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -28.88 | **-25.56** | -32.7 / -26.0 / -16.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4136` (`v3`: 825 · `v4`: 1516 · `v5`: 1795)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,860,161.37` vs AEMO Baseline `A$1,562,128.31` (**+298,033.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,829,151.45` vs AEMO Baseline `A$1,531,711.79` (**+297,439.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,517.98` vs AEMO Baseline `A$51,659.35` (**-6,141.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,870,082.40` (`386.2 MWh`) vs AEMO Baseline `A$1,577,929.57` (`260.4 MWh`) (**+292,152.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.46 | 9.89 | -26.5% |
| QLD1 | 11.56 | 8.62 | -25.4% |
| SA1 | 33.00 | 27.29 | -17.3% |
| TAS1 | 19.51 | 13.78 | -29.4% |
| VIC1 | 25.43 | 18.23 | -28.3% |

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
