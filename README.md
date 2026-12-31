# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T03:30:00+11:00`
- **Published (Sydney):** `2027-01-01T03:22:11.547852+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `5eade79a3620c4216c4f42e8265fdd882c9fcbaab869425e644f546ff1f45ac0`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-0330.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 101.89 | **97.80** | 87.8 / 97.8 / 107.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.56 | **95.69** | 86.9 / 95.3 / 105.3 | +0.0 MW | +0.0 MW |
| **SA1** | 128.99 | **104.54** | 82.7 / 105.3 / 124.3 | +100.0 MW | +100.0 MW |
| **TAS1** | 120.91 | **101.73** | 82.3 / 103.1 / 117.1 | +100.0 MW | +100.0 MW |
| **VIC1** | 120.05 | **102.29** | 85.2 / 103.1 / 117.2 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6231` (`v3`: 825 · `v4`: 1516 · `v5`: 3890)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,463,502.33` vs AEMO Baseline `A$2,043,489.53` (**+420,012.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,417,332.10` vs AEMO Baseline `A$2,000,262.66` (**+417,069.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,321.99` vs AEMO Baseline `A$71,180.62` (**-8,858.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,506,825.84` (`790.8 MWh`) vs AEMO Baseline `A$2,104,316.58` (`852.9 MWh`) (**+402,509.26**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.86 | 9.17 | -22.7% |
| QLD1 | 10.89 | 8.11 | -25.5% |
| SA1 | 26.48 | 21.53 | -18.7% |
| TAS1 | 19.45 | 13.53 | -30.5% |
| VIC1 | 22.60 | 16.25 | -28.1% |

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
