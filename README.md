# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-16T21:45:00+11:00`
- **Published (Sydney):** `2026-12-16T21:37:13.729053+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `6d2561a2b33a5ca65252448a849c525b034ada23875fcc95727c31307768a5ad`
- **DigiCert Timestamp Proof:** `receipts/20261216/seal-20261216-2145.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 126.81 | **124.17** | 114.7 / 124.1 / 134.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 122.54 | **129.66** | 120.9 / 129.1 / 140.2 | +0.0 MW | +0.0 MW |
| **SA1** | 241.50 | **251.54** | 224.0 / 248.5 / 288.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 170.65 | **160.20** | 134.6 / 161.2 / 182.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 193.60 | **187.97** | 168.8 / 187.5 / 208.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-16 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2053` (`v3`: 825 · `v4`: 1228)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,083,553.01` vs AEMO Baseline `A$907,810.32` (**+175,742.69**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,067,998.95` vs AEMO Baseline `A$892,107.28` (**+175,891.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$25,395.19` vs AEMO Baseline `A$29,944.28` (**-4,549.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,079,780.46` (`491.7 MWh`) vs AEMO Baseline `A$890,937.73` (`410.2 MWh`) (**+188,842.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.48 | 11.42 | -30.7% |
| QLD1 | 14.03 | 10.29 | -26.7% |
| SA1 | 49.44 | 41.68 | -15.7% |
| TAS1 | 14.77 | 12.11 | -18.0% |
| VIC1 | 16.73 | 13.17 | -21.3% |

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
