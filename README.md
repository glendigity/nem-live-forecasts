# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T21:15:00+11:00`
- **Published (Sydney):** `2026-12-21T21:07:12.421922+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `8663decc205be88cda3d04445d82fc44803f79e12d5aa209e1b142619ba30cfd`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-2115.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.00 | **111.20** | 101.2 / 111.8 / 119.5 | +100.0 MW | +100.0 MW |
| **QLD1** | 100.17 | **99.59** | 92.2 / 99.7 / 106.4 | +0.0 MW | +0.0 MW |
| **SA1** | 190.00 | **185.02** | 133.3 / 184.0 / 239.3 | +100.0 MW | +100.0 MW |
| **TAS1** | 73.14 | **82.04** | 65.0 / 81.4 / 101.1 | +0.0 MW | -100.0 MW |
| **VIC1** | 40.00 | **88.50** | 56.8 / 87.8 / 120.1 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3440` (`v3`: 825 · `v4`: 1516 · `v5`: 1099)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,479,526.26` vs AEMO Baseline `A$1,233,023.01` (**+246,503.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,454,409.63` vs AEMO Baseline `A$1,208,100.87` (**+246,308.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,591.93` vs AEMO Baseline `A$44,535.55` (**-5,943.62**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,490,534.11` (`479.6 MWh`) vs AEMO Baseline `A$1,241,643.27` (`432.1 MWh`) (**+248,890.84**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.62 | 10.57 | -27.7% |
| QLD1 | 12.65 | 9.34 | -26.2% |
| SA1 | 34.69 | 28.61 | -17.5% |
| TAS1 | 16.49 | 12.65 | -23.3% |
| VIC1 | 17.82 | 13.20 | -25.9% |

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
