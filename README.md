# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T11:50:00+11:00`
- **Published (Sydney):** `2026-12-23T11:42:38.467974+11:00` (**`+142s`** before interval start)
- **SHA-256 Digest:** `e8159c06f3f4aacce60566eb16501d90e1c1c75d77ce49cdcea02745fe2dfe9e`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1150.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 71.17 | **71.59** | 59.5 / 71.1 / 85.4 | +0.0 MW | -100.0 MW |
| **QLD1** | 65.50 | **64.08** | 52.4 / 64.2 / 75.4 | +0.0 MW | +0.0 MW |
| **SA1** | -7.01 | **-8.74** | -13.3 / -8.6 / -4.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 25.15 | **22.28** | 13.2 / 22.6 / 29.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **-1.24** | -6.0 / -1.3 / 3.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3885` (`v3`: 825 · `v4`: 1516 · `v5`: 1544)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,821,905.05` vs AEMO Baseline `A$1,541,862.41` (**+280,042.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,792,299.91` vs AEMO Baseline `A$1,512,715.53` (**+279,584.37**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,419.54` vs AEMO Baseline `A$50,494.80` (**-6,075.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,843,189.01` (`542.6 MWh`) vs AEMO Baseline `A$1,555,021.65` (`195.9 MWh`) (**+288,167.36**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.73 | 10.00 | -27.2% |
| QLD1 | 11.79 | 8.77 | -25.7% |
| SA1 | 34.43 | 28.38 | -17.6% |
| TAS1 | 17.81 | 13.92 | -21.9% |
| VIC1 | 26.83 | 19.13 | -28.7% |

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
