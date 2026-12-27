# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T01:15:00+11:00`
- **Published (Sydney):** `2026-12-28T01:07:09.774578+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `8346a9387f352854703185fb99d4557545a2dd53034e716f89d5db75f2346841`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-0115.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 122.73 | **113.93** | 104.7 / 114.4 / 121.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.08 | **105.86** | 98.6 / 105.8 / 113.1 | +0.0 MW | +0.0 MW |
| **SA1** | 143.80 | **133.47** | 113.3 / 133.1 / 154.6 | +0.0 MW | +100.0 MW |
| **TAS1** | 125.26 | **111.67** | 97.2 / 112.7 / 122.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 135.58 | **123.10** | 109.6 / 123.5 / 135.3 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5124` (`v3`: 825 · `v4`: 1516 · `v5`: 2783)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,066,636.11` vs AEMO Baseline `A$1,705,265.71` (**+361,370.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,029,118.97` vs AEMO Baseline `A$1,669,652.53` (**+359,466.43**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,661.36` vs AEMO Baseline `A$57,184.83` (**-6,523.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,089,877.01` (`551.7 MWh`) vs AEMO Baseline `A$1,746,764.25` (`648.1 MWh`) (**+343,112.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.53 | 9.43 | -24.7% |
| QLD1 | 10.62 | 7.97 | -25.0% |
| SA1 | 27.88 | 23.14 | -17.0% |
| TAS1 | 18.99 | 13.18 | -30.6% |
| VIC1 | 22.59 | 16.29 | -27.9% |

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
