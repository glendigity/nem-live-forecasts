# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T00:55:00+11:00`
- **Published (Sydney):** `2026-12-22T00:47:48.884765+11:00` (**`+132s`** before interval start)
- **SHA-256 Digest:** `c6e94e9bfc4b1566c370570defe384ae9057beb3d31b1bf01acaf28c235ec576`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-0055.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 110.11 | **100.44** | 89.3 / 101.2 / 109.6 | +0.0 MW | +100.0 MW |
| **QLD1** | 93.09 | **91.98** | 83.5 / 92.2 / 99.5 | +100.0 MW | +0.0 MW |
| **SA1** | 107.51 | **98.39** | 72.5 / 99.5 / 121.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 45.34 | **53.29** | 43.8 / 52.4 / 65.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **25.06** | 12.4 / 23.8 / 40.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3482` (`v3`: 825 · `v4`: 1516 · `v5`: 1141)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,495,206.80` vs AEMO Baseline `A$1,237,494.68` (**+257,712.12**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,469,877.63` vs AEMO Baseline `A$1,212,365.45` (**+257,512.18**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,682.84` vs AEMO Baseline `A$44,679.54` (**-5,996.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,506,049.39` (`349.4 MWh`) vs AEMO Baseline `A$1,258,777.40` (`424.9 MWh`) (**+247,272.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.54 | 10.50 | -27.8% |
| QLD1 | 12.54 | 9.27 | -26.1% |
| SA1 | 34.44 | 28.37 | -17.6% |
| TAS1 | 16.37 | 12.57 | -23.2% |
| VIC1 | 17.81 | 13.19 | -26.0% |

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
