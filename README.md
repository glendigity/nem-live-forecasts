# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T13:55:00+11:00`
- **Published (Sydney):** `2026-12-22T13:47:47.753328+11:00` (**`+133s`** before interval start)
- **SHA-256 Digest:** `5e5091b6801a180092888bb704c75ba9f1c196f7b84a6965803aaff353d088cc`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1355.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 92.94 | **97.78** | 84.5 / 97.5 / 112.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 89.16 | **92.97** | 82.0 / 92.5 / 105.6 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **34.27** | -11.1 / 29.3 / 96.0 | +0.0 MW | -100.0 MW |
| **TAS1** | -7.31 | **51.58** | -15.2 / 46.8 / 135.1 | +100.0 MW | -100.0 MW |
| **VIC1** | -265.19 | **-36.62** | -157.0 / -40.7 / 79.9 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3629` (`v3`: 825 · `v4`: 1516 · `v5`: 1288)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,525,845.84` vs AEMO Baseline `A$1,275,638.55` (**+250,207.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,499,391.26` vs AEMO Baseline `A$1,249,265.35` (**+250,125.90**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,405.83` vs AEMO Baseline `A$45,370.10` (**-5,964.28**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,541,799.92` (`416.3 MWh`) vs AEMO Baseline `A$1,284,917.90` (`262.8 MWh`) (**+256,882.02**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.24 | 10.26 | -28.0% |
| QLD1 | 12.18 | 9.02 | -25.9% |
| SA1 | 33.45 | 27.50 | -17.8% |
| TAS1 | 16.64 | 12.77 | -23.2% |
| VIC1 | 18.54 | 13.38 | -27.8% |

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
