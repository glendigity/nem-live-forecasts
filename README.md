# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T14:55:00+11:00`
- **Published (Sydney):** `2026-12-23T14:47:11.034471+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `aaef0719a0c6636ea7503b509661fe20ec2cc10cf86606e1f437cc277cee193b`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1455.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 97.00 | **106.70** | 90.8 / 105.4 / 126.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.00 | **73.24** | 59.7 / 73.5 / 86.1 | -100.0 MW | -100.0 MW |
| **SA1** | -8.00 | **-11.91** | -19.5 / -11.2 / -7.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.15 | **27.69** | 4.6 / 27.4 / 52.3 | +0.0 MW | +100.0 MW |
| **VIC1** | -6.62 | **-11.62** | -19.9 / -11.1 / -5.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3917` (`v3`: 825 · `v4`: 1516 · `v5`: 1576)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,823,355.72` vs AEMO Baseline `A$1,538,703.25` (**+284,652.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,793,655.21` vs AEMO Baseline `A$1,509,331.38` (**+284,323.83**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,560.01` vs AEMO Baseline `A$50,637.34` (**-6,077.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,848,690.50` (`563.6 MWh`) vs AEMO Baseline `A$1,556,708.23` (`336.5 MWh`) (**+291,982.27**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.70 | 10.01 | -26.9% |
| QLD1 | 11.75 | 8.75 | -25.6% |
| SA1 | 34.16 | 28.17 | -17.5% |
| TAS1 | 17.88 | 13.85 | -22.5% |
| VIC1 | 26.63 | 19.00 | -28.7% |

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
