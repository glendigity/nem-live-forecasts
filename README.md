# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T21:10:00+11:00`
- **Published (Sydney):** `2026-12-22T21:02:12.043038+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `4e05b51dd6ddda9e086bc4ee76993ff25eb6e71fd6c6faf2358ed20c1271b324`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-2110.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.67 | **127.34** | 115.7 / 127.8 / 137.6 | +100.0 MW | +100.0 MW |
| **QLD1** | 118.62 | **117.97** | 109.8 / 117.9 / 126.1 | +0.0 MW | +0.0 MW |
| **SA1** | 105.55 | **103.78** | 52.7 / 102.3 / 160.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.82 | **67.73** | 21.8 / 64.3 / 119.7 | +100.0 MW | -100.0 MW |
| **VIC1** | -7.05 | **96.05** | 43.7 / 92.1 / 149.6 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3715` (`v3`: 825 · `v4`: 1516 · `v5`: 1374)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,776,222.34` vs AEMO Baseline `A$1,477,924.45` (**+298,297.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,747,974.78` vs AEMO Baseline `A$1,449,868.63` (**+298,106.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,682.26` vs AEMO Baseline `A$48,676.34` (**-5,994.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,784,969.41` (`464.9 MWh`) vs AEMO Baseline `A$1,503,671.28` (`560.0 MWh`) (**+281,298.13**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.06 | 10.20 | -27.5% |
| QLD1 | 12.03 | 8.93 | -25.7% |
| SA1 | 35.44 | 29.15 | -17.8% |
| TAS1 | 17.95 | 14.03 | -21.8% |
| VIC1 | 27.44 | 19.50 | -28.9% |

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
