# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T03:00:00+11:00`
- **Published (Sydney):** `2026-12-17T02:52:13.272742+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `f5cb9b8f33d5b272c5ed4af627a350162acde94bba8a5e56f9a355dd007700a3`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0300.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 121.26 | **117.11** | 109.3 / 117.4 / 123.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **108.12** | 101.8 / 108.1 / 114.5 | +0.0 MW | +0.0 MW |
| **SA1** | 101.50 | **108.28** | 99.1 / 107.4 / 120.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 85.15 | **85.79** | 81.6 / 85.4 / 91.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 81.27 | **81.89** | 75.6 / 81.7 / 88.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2110` (`v3`: 825 · `v4`: 1285)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,116,924.43` vs AEMO Baseline `A$908,939.83` (**+207,984.60**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,100,995.56` vs AEMO Baseline `A$892,876.57` (**+208,118.99**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$26,060.83` vs AEMO Baseline `A$30,641.02` (**-4,580.19**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,114,598.88` (`369.5 MWh`) vs AEMO Baseline `A$925,655.35` (`521.1 MWh`) (**+188,943.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.32 | 11.32 | -30.7% |
| QLD1 | 13.83 | 10.19 | -26.4% |
| SA1 | 48.60 | 40.97 | -15.7% |
| TAS1 | 14.79 | 12.29 | -16.9% |
| VIC1 | 16.84 | 13.47 | -20.0% |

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
