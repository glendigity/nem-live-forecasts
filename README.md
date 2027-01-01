# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T16:25:00+11:00`
- **Published (Sydney):** `2027-01-01T16:18:21.308434+11:00` (**`+99s`** before interval start)
- **SHA-256 Digest:** `2f98ede7ace21b4811a8cf709570d967da65df01e64eb0b310374839f50bdff8`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-1625.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -6.17 | **-1.36** | -7.2 / -1.9 / 6.4 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.00 | **-4.18** | -9.6 / -4.6 / 2.6 | -100.0 MW | +0.0 MW |
| **SA1** | -55.50 | **-103.63** | -160.5 / -95.5 / -67.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -56.95 | **-39.20** | -56.1 / -40.4 / -18.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -360.06 | **-12.86** | -84.2 / -12.8 / 40.0 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6357` (`v3`: 825 · `v4`: 1516 · `v5`: 4016)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,537,013.48` vs AEMO Baseline `A$2,094,841.33` (**+442,172.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,489,529.22` vs AEMO Baseline `A$2,050,632.61` (**+438,896.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,343.79` vs AEMO Baseline `A$72,224.29` (**-8,880.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,552,873.01` (`631.4 MWh`) vs AEMO Baseline `A$2,122,856.89` (`587.6 MWh`) (**+430,016.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.77 | 9.11 | -22.6% |
| QLD1 | 10.78 | 8.02 | -25.6% |
| SA1 | 26.60 | 21.51 | -19.1% |
| TAS1 | 19.32 | 13.49 | -30.2% |
| VIC1 | 22.36 | 16.05 | -28.2% |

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
