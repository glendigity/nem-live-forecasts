# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T05:35:00+11:00`
- **Published (Sydney):** `2026-12-26T05:27:44.269836+11:00` (**`+136s`** before interval start)
- **SHA-256 Digest:** `c1271aa2bf2330f19b792eeb2c4527258a79ab49a09abb1613780bd2bf55e737`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-0535.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.77 | **76.40** | 62.6 / 77.2 / 88.3 | +100.0 MW | +100.0 MW |
| **QLD1** | 89.88 | **81.09** | 67.2 / 81.4 / 94.0 | +100.0 MW | +100.0 MW |
| **SA1** | 33.30 | **29.83** | 20.9 / 29.8 / 38.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 40.10 | **2.94** | -21.6 / 1.6 / 33.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -0.56 | **-1.67** | -6.2 / -1.7 / 2.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4636` (`v3`: 825 · `v4`: 1516 · `v5`: 2295)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,918,677.22` vs AEMO Baseline `A$1,601,332.50` (**+317,344.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,885,281.79` vs AEMO Baseline `A$1,569,023.68` (**+316,258.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,146.13` vs AEMO Baseline `A$54,275.83` (**-6,129.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,938,643.20` (`703.5 MWh`) vs AEMO Baseline `A$1,631,249.78` (`654.7 MWh`) (**+307,393.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.98 | 9.70 | -25.3% |
| QLD1 | 11.01 | 8.21 | -25.4% |
| SA1 | 29.97 | 24.88 | -17.0% |
| TAS1 | 19.25 | 13.60 | -29.4% |
| VIC1 | 24.20 | 17.33 | -28.4% |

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
