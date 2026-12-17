# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T07:30:00+11:00`
- **Published (Sydney):** `2026-12-18T07:22:51.661156+11:00` (**`+129s`** before interval start)
- **SHA-256 Digest:** `7a7110a233d1802d751a2d1ad7ac14965f60714326cccf770bf51a0c5a09c3bf`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0730.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 98.60 | **101.07** | 88.4 / 100.4 / 115.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 94.38 | **98.95** | 86.8 / 98.4 / 112.5 | +0.0 MW | +0.0 MW |
| **SA1** | -7.56 | **-13.02** | -26.4 / -11.4 / -5.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -6.27 | **-8.43** | -15.2 / -8.1 / -2.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.38 | **-9.78** | -18.1 / -9.8 / -1.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2445` (`v3`: 825 · `v4`: 1516 · `v5`: 104)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,179,965.09` vs AEMO Baseline `A$952,387.89` (**+227,577.19**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,161,990.46` vs AEMO Baseline `A$934,117.65` (**+227,872.81**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,854.80` vs AEMO Baseline `A$34,711.68` (**-4,856.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,170,349.76` (`105.5 MWh`) vs AEMO Baseline `A$954,905.03` (`263.3 MWh`) (**+215,444.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.58 | 11.33 | -31.6% |
| QLD1 | 14.47 | 10.62 | -26.6% |
| SA1 | 43.31 | 36.43 | -15.9% |
| TAS1 | 15.73 | 12.12 | -22.9% |
| VIC1 | 15.94 | 12.82 | -19.6% |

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
