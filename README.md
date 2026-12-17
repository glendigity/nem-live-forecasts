# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T02:05:00+11:00`
- **Published (Sydney):** `2026-12-18T01:57:13.562985+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `6696b46734231478914b4b438db54c2a22fca6e53600e788c6525d1bc620befd`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0205.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 140.38 | **122.75** | 109.2 / 123.7 / 133.9 | +0.0 MW | +100.0 MW |
| **QLD1** | 128.90 | **123.27** | 111.8 / 123.6 / 133.9 | +85.0 MW | +100.0 MW |
| **SA1** | 97.09 | **89.83** | 74.1 / 91.1 / 100.9 | +100.0 MW | +0.0 MW |
| **TAS1** | 61.22 | **56.77** | 46.4 / 57.2 / 65.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 10.60 | **12.22** | 5.7 / 11.3 / 21.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2381` (`v3`: 825 · `v4`: 1516 · `v5`: 40)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,169,403.93` vs AEMO Baseline `A$938,254.54` (**+231,149.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,151,859.30` vs AEMO Baseline `A$920,334.30` (**+231,525.00**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,421.18` vs AEMO Baseline `A$34,210.62` (**-4,789.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,157,127.62` (`271.0 MWh`) vs AEMO Baseline `A$948,984.51` (`459.0 MWh`) (**+208,143.12**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.71 | 11.44 | -31.5% |
| QLD1 | 14.65 | 10.72 | -26.9% |
| SA1 | 44.19 | 37.19 | -15.9% |
| TAS1 | 15.76 | 12.14 | -23.0% |
| VIC1 | 15.99 | 12.84 | -19.7% |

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
