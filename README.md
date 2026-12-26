# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T12:50:00+11:00`
- **Published (Sydney):** `2026-12-26T12:43:33.916212+11:00` (**`+87s`** before interval start)
- **SHA-256 Digest:** `c944c4fe28660c18365ddd8580fdc00d5a8b8fcaf9a43896ddeda0e1db55cf9e`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-1250.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -8.47 | **-8.36** | -12.5 / -8.4 / -4.2 | +0.0 MW | +0.0 MW |
| **QLD1** | -7.21 | **-8.63** | -12.2 / -8.5 / -5.4 | +0.0 MW | +0.0 MW |
| **SA1** | -14.68 | **-11.70** | -18.9 / -12.1 / -3.3 | +0.0 MW | -100.0 MW |
| **TAS1** | 73.08 | **-2.65** | -29.2 / -4.1 / 32.4 | +0.0 MW | +100.0 MW |
| **VIC1** | -12.60 | **-11.51** | -17.1 / -11.5 / -6.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4714` (`v3`: 825 · `v4`: 1516 · `v5`: 2373)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,933,640.68` vs AEMO Baseline `A$1,612,320.61` (**+321,320.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,899,690.03` vs AEMO Baseline `A$1,579,578.46` (**+320,111.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,415.93` vs AEMO Baseline `A$54,550.17` (**-6,134.25**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,948,105.96` (`502.6 MWh`) vs AEMO Baseline `A$1,634,128.63` (`435.5 MWh`) (**+313,977.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.88 | 9.64 | -25.2% |
| QLD1 | 10.89 | 8.13 | -25.4% |
| SA1 | 29.56 | 24.53 | -17.0% |
| TAS1 | 19.43 | 13.57 | -30.1% |
| VIC1 | 23.88 | 17.13 | -28.3% |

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
