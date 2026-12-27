# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T06:40:00+11:00`
- **Published (Sydney):** `2026-12-28T06:32:10.124187+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `4f9b8acea5aa37964c6a4d959e546825e9431f222d521fa98225d7209ed71015`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-0640.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.47 | **102.96** | 90.8 / 103.8 / 112.8 | +0.0 MW | +100.0 MW |
| **QLD1** | 101.84 | **97.01** | 86.8 / 97.3 / 106.1 | +0.0 MW | +0.0 MW |
| **SA1** | 120.44 | **113.23** | 93.8 / 113.3 / 132.6 | +100.0 MW | +100.0 MW |
| **TAS1** | 108.30 | **96.54** | 83.4 / 97.5 / 106.5 | +0.0 MW | +100.0 MW |
| **VIC1** | 116.86 | **104.32** | 90.7 / 105.1 / 115.5 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5189` (`v3`: 825 · `v4`: 1516 · `v5`: 2848)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,121,708.78` vs AEMO Baseline `A$1,741,583.67` (**+380,125.12**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,083,726.41` vs AEMO Baseline `A$1,705,670.49` (**+378,055.92**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,948.48` vs AEMO Baseline `A$58,027.92` (**-7,079.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,087,771.52` (`63.8 MWh`) vs AEMO Baseline `A$1,744,390.63` (`322.8 MWh`) (**+343,380.89**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.47 | 9.39 | -24.7% |
| QLD1 | 10.55 | 7.92 | -24.9% |
| SA1 | 27.77 | 22.97 | -17.3% |
| TAS1 | 18.89 | 13.11 | -30.6% |
| VIC1 | 22.50 | 16.19 | -28.1% |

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
