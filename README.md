# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T04:35:00+11:00`
- **Published (Sydney):** `2027-01-01T04:27:51.794028+11:00` (**`+129s`** before interval start)
- **SHA-256 Digest:** `69b2f2504b94385a793ac169d0cff8eb192814ab6795ba423c45f2232de58895`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-0435.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 99.31 | **94.62** | 83.9 / 94.7 / 105.3 | +100.0 MW | +0.0 MW |
| **QLD1** | 89.88 | **92.12** | 82.9 / 91.9 / 101.9 | +100.0 MW | +0.0 MW |
| **SA1** | 92.44 | **91.19** | 80.4 / 91.1 / 102.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 90.89 | **89.53** | 79.9 / 89.5 / 99.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 93.87 | **91.08** | 80.8 / 91.1 / 101.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6242` (`v3`: 825 · `v4`: 1516 · `v5`: 3901)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,464,931.37` vs AEMO Baseline `A$2,043,489.53` (**+421,441.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,418,744.46` vs AEMO Baseline `A$2,000,262.66` (**+418,481.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,556.82` vs AEMO Baseline `A$71,415.83` (**-8,859.01**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,507,221.93` (`772.7 MWh`) vs AEMO Baseline `A$2,104,789.71` (`852.9 MWh`) (**+402,432.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.85 | 9.16 | -22.7% |
| QLD1 | 10.88 | 8.10 | -25.6% |
| SA1 | 26.45 | 21.50 | -18.7% |
| TAS1 | 19.43 | 13.51 | -30.5% |
| VIC1 | 22.58 | 16.23 | -28.1% |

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
