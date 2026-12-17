# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T00:30:00+11:00`
- **Published (Sydney):** `2026-12-18T00:22:09.128297+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `15f9eb7ebbe3fa951eafb0a4be1adbe0fc200d0b902020cc6b9ece5d19c902d1`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0030.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 123.03 | **118.31** | 106.7 / 118.2 / 130.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 110.13 | **112.53** | 101.9 / 112.4 / 123.6 | +0.0 MW | +0.0 MW |
| **SA1** | 83.97 | **84.33** | 69.7 / 85.1 / 96.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 53.43 | **56.81** | 44.5 / 56.4 / 70.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 8.94 | **24.56** | 4.6 / 20.9 / 54.1 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2363` (`v3`: 825 · `v4`: 1516 · `v5`: 22)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,168,024.68` vs AEMO Baseline `A$932,686.42` (**+235,338.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,150,530.05` vs AEMO Baseline `A$914,849.51` (**+235,680.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,252.26` vs AEMO Baseline `A$34,045.86` (**-4,793.60**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,155,135.61` (`275.0 MWh`) vs AEMO Baseline `A$946,302.70` (`499.2 MWh`) (**+208,832.91**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.67 | 11.43 | -31.5% |
| QLD1 | 14.67 | 10.71 | -27.0% |
| SA1 | 44.41 | 37.40 | -15.8% |
| TAS1 | 15.77 | 12.16 | -22.9% |
| VIC1 | 16.02 | 12.86 | -19.7% |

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
