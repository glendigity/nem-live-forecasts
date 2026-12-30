# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T06:35:00+11:00`
- **Published (Sydney):** `2026-12-31T06:27:19.731182+11:00` (**`+161s`** before interval start)
- **SHA-256 Digest:** `52dcb61279fcbffeb0d330767336b6dbcf71ee95eeaafecec4f774287543ef92`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-0635.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 117.65 | **103.26** | 91.7 / 103.5 / 114.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 100.73 | **94.64** | 84.4 / 94.7 / 104.8 | +0.0 MW | +0.0 MW |
| **SA1** | 113.36 | **104.30** | 89.0 / 104.7 / 118.3 | +0.0 MW | +100.0 MW |
| **TAS1** | 190.02 | **107.89** | 82.7 / 108.8 / 131.0 | +100.0 MW | +100.0 MW |
| **VIC1** | 112.12 | **99.56** | 87.4 / 99.9 / 110.5 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6000` (`v3`: 825 · `v4`: 1516 · `v5`: 3659)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,397,129.88` vs AEMO Baseline `A$1,982,179.02` (**+414,950.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,352,658.85` vs AEMO Baseline `A$1,940,692.51` (**+411,966.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,665.00` vs AEMO Baseline `A$69,472.74` (**-8,807.75**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,026.64` (`346.7 MWh`) vs AEMO Baseline `A$2,004,174.57` (`440.7 MWh`) (**+393,852.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.06 | 9.26 | -23.2% |
| QLD1 | 10.99 | 8.16 | -25.7% |
| SA1 | 26.78 | 21.64 | -19.2% |
| TAS1 | 19.79 | 13.58 | -31.4% |
| VIC1 | 23.14 | 16.62 | -28.2% |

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
