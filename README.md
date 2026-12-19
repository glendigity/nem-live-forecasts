# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T21:00:00+11:00`
- **Published (Sydney):** `2026-12-19T20:52:13.505162+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `f39bb1c748e94c4551aa5f98869862eeaccdf400edc2737c1a9770b7cad1115e`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-2100.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.92 | **95.47** | 82.6 / 96.3 / 105.9 | +100.0 MW | +100.0 MW |
| **QLD1** | 93.09 | **88.05** | 78.9 / 88.3 / 96.2 | +100.0 MW | +0.0 MW |
| **SA1** | 80.64 | **70.23** | 54.1 / 71.3 / 82.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 54.52 | **50.51** | 42.0 / 50.9 / 57.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.50 | **20.16** | 10.6 / 18.3 / 35.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2877` (`v3`: 825 · `v4`: 1516 · `v5`: 536)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,267,543.97` vs AEMO Baseline `A$1,036,378.69` (**+231,165.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,246,749.91` vs AEMO Baseline `A$1,015,255.29` (**+231,494.62**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,885.61` vs AEMO Baseline `A$37,846.41` (**-4,960.80**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,297,187.29` (`756.8 MWh`) vs AEMO Baseline `A$1,080,082.63` (`874.5 MWh`) (**+217,104.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.81 | 11.21 | -29.1% |
| QLD1 | 13.74 | 10.13 | -26.2% |
| SA1 | 38.29 | 32.30 | -15.6% |
| TAS1 | 14.91 | 11.89 | -20.3% |
| VIC1 | 15.19 | 12.49 | -17.8% |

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
