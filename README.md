# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T13:35:00+11:00`
- **Published (Sydney):** `2026-12-30T13:27:40.421179+11:00` (**`+140s`** before interval start)
- **SHA-256 Digest:** `33df13e815a1ade42f675743464bbb6afb691914b0e5dbca4c182f6caca354d7`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1335.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.67 | **94.72** | 81.5 / 93.5 / 112.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 49.83 | **80.43** | 60.8 / 78.6 / 105.0 | +0.0 MW | -100.0 MW |
| **SA1** | -20.00 | **-20.18** | -29.1 / -19.8 / -12.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -12.90 | **-10.88** | -17.4 / -11.5 / -2.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -12.11 | **-12.04** | -18.3 / -12.0 / -5.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5803` (`v3`: 825 · `v4`: 1516 · `v5`: 3462)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,334,872.15` vs AEMO Baseline `A$1,944,004.68` (**+390,867.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,291,899.08` vs AEMO Baseline `A$1,903,756.22` (**+388,142.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$57,613.11` vs AEMO Baseline `A$66,223.55` (**-8,610.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,339,136.69` (`274.1 MWh`) vs AEMO Baseline `A$1,956,335.34` (`240.7 MWh`) (**+382,801.35**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.05 | 9.25 | -23.2% |
| QLD1 | 10.72 | 8.04 | -25.0% |
| SA1 | 27.40 | 22.15 | -19.2% |
| TAS1 | 20.03 | 13.71 | -31.6% |
| VIC1 | 23.62 | 16.97 | -28.1% |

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
