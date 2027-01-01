# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T05:55:00+11:00`
- **Published (Sydney):** `2027-01-02T05:47:10.236518+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `76000b39eb2d94be0c44458a1ec936d54cb3dffd078ac14359dda73437119a50`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-0555.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 79.95 | **68.17** | 55.8 / 69.1 / 78.5 | +0.0 MW | +100.0 MW |
| **QLD1** | 65.48 | **62.21** | 53.0 / 62.6 / 70.5 | +0.0 MW | +0.0 MW |
| **SA1** | 82.00 | **80.54** | 70.9 / 80.5 / 90.5 | +100.0 MW | +0.0 MW |
| **TAS1** | 90.29 | **89.66** | 81.8 / 89.6 / 97.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 92.00 | **90.59** | 81.8 / 90.5 / 99.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6515` (`v3`: 825 · `v4`: 1516 · `v5`: 4174)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,576,951.15` vs AEMO Baseline `A$2,113,677.83` (**+463,273.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,528,623.00` vs AEMO Baseline `A$2,068,857.83` (**+459,765.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,463.20` vs AEMO Baseline `A$73,276.65` (**-8,813.45**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,595,469.52` (`506.5 MWh`) vs AEMO Baseline `A$2,152,121.16` (`599.3 MWh`) (**+443,348.36**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.60 | 8.98 | -22.7% |
| QLD1 | 10.63 | 7.93 | -25.4% |
| SA1 | 26.16 | 21.16 | -19.1% |
| TAS1 | 19.04 | 13.31 | -30.1% |
| VIC1 | 22.17 | 15.80 | -28.7% |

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
