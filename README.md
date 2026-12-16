# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-16T22:55:00+11:00`
- **Published (Sydney):** `2026-12-16T22:47:10.283839+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `ca784550c8a71737f754e1691468a3f44b309e4551e0a0ad481c446381b49391`
- **DigiCert Timestamp Proof:** `receipts/20261216/seal-20261216-2255.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 122.55 | **117.55** | 106.1 / 117.5 / 129.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 114.70 | **117.58** | 108.4 / 117.3 / 127.6 | +0.0 MW | +0.0 MW |
| **SA1** | 299.44 | **272.03** | 233.3 / 270.3 / 315.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 254.96 | **214.20** | 175.6 / 214.9 / 250.9 | +100.0 MW | +100.0 MW |
| **VIC1** | 290.33 | **252.11** | 210.8 / 249.7 / 300.1 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-16 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2064` (`v3`: 825 · `v4`: 1239)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,081,692.10` vs AEMO Baseline `A$906,758.71` (**+174,933.39**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,066,104.70` vs AEMO Baseline `A$891,019.00` (**+175,085.70**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$25,763.94` vs AEMO Baseline `A$30,313.03` (**-4,549.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,077,863.05` (`489.0 MWh`) vs AEMO Baseline `A$890,908.76` (`403.8 MWh`) (**+186,954.30**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.44 | 11.39 | -30.7% |
| QLD1 | 14.00 | 10.26 | -26.7% |
| SA1 | 49.27 | 41.55 | -15.7% |
| TAS1 | 14.76 | 12.12 | -17.9% |
| VIC1 | 16.73 | 13.18 | -21.2% |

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
