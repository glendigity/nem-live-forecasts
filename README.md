# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T07:10:00+11:00`
- **Published (Sydney):** `2026-12-30T07:02:13.199456+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `aace1aac61dcd2ce9be58233ea984e3449c49fcfd7927a9d31f6f1d033d95dc7`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0710.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 89.49 | **86.92** | 76.4 / 86.9 / 97.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 88.16 | **89.68** | 78.1 / 89.4 / 102.1 | +0.0 MW | +0.0 MW |
| **SA1** | 37.29 | **34.68** | 18.8 / 35.2 / 48.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 6.68 | **5.60** | -7.3 / 4.0 / 23.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 6.33 | **3.73** | -1.4 / 3.9 / 8.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5736` (`v3`: 825 · `v4`: 1516 · `v5`: 3395)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,336,995.72` vs AEMO Baseline `A$1,944,004.25` (**+392,991.48**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,294,206.02` vs AEMO Baseline `A$1,903,829.35` (**+390,376.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,397.42` vs AEMO Baseline `A$64,965.54` (**-8,568.12**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,333,393.26` (`249.7 MWh`) vs AEMO Baseline `A$1,952,265.57` (`253.6 MWh`) (**+381,127.70**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.11 | 9.24 | -23.7% |
| QLD1 | 10.77 | 8.08 | -25.0% |
| SA1 | 27.35 | 22.10 | -19.2% |
| TAS1 | 20.01 | 13.79 | -31.1% |
| VIC1 | 23.83 | 17.12 | -28.2% |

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
