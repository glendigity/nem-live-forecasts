# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T22:40:00+11:00`
- **Published (Sydney):** `2026-12-21T22:33:26.352634+11:00` (**`+94s`** before interval start)
- **SHA-256 Digest:** `f17fffe13cb01fd907b2682ba2eed3fe028206d45e9ccafcbef9815eeedc3982`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-2240.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.93 | **99.39** | 90.1 / 99.9 / 107.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.83 | **95.93** | 88.7 / 95.9 / 103.1 | +0.0 MW | +0.0 MW |
| **SA1** | 100.35 | **101.57** | 89.7 / 101.8 / 112.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 103.08 | **100.42** | 91.0 / 100.9 / 107.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 96.21 | **94.88** | 85.0 / 95.2 / 103.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3458` (`v3`: 825 · `v4`: 1516 · `v5`: 1117)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,495,830.27` vs AEMO Baseline `A$1,238,353.26` (**+257,477.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,470,549.85` vs AEMO Baseline `A$1,213,315.71` (**+257,234.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,590.72` vs AEMO Baseline `A$44,575.84` (**-5,985.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,492,598.41` (`335.4 MWh`) vs AEMO Baseline `A$1,248,046.44` (`407.2 MWh`) (**+244,551.97**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.59 | 10.54 | -27.7% |
| QLD1 | 12.60 | 9.31 | -26.1% |
| SA1 | 34.59 | 28.52 | -17.6% |
| TAS1 | 16.43 | 12.62 | -23.2% |
| VIC1 | 17.85 | 13.19 | -26.1% |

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
