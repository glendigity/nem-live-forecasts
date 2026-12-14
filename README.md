# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T01:10:00+11:00`
- **Published (Sydney):** `2026-12-15T01:02:08.565129+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `83dd9578e8daad0c8d15c43d5124374619e33b6814d049b71432b0494faaf13b`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-0110.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 145.51 | **139.04** | 129.9 / 139.3 / 147.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 114.73 | **117.02** | 109.9 / 117.0 / 124.4 | +0.0 MW | +0.0 MW |
| **SA1** | 123.47 | **127.17** | 117.6 / 126.4 / 139.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 111.62 | **111.21** | 104.9 / 111.3 / 117.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 125.25 | **123.57** | 115.5 / 123.5 / 131.7 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1851` (`v3`: 825 · `v4`: 1026)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$627,208.19` vs AEMO Baseline `A$458,145.63` (**+169,062.56**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$613,160.38` vs AEMO Baseline `A$443,964.67` (**+169,195.70**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$21,618.67` vs AEMO Baseline `A$23,446.21` (**-1,827.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$645,880.29` (`587.6 MWh`) vs AEMO Baseline `A$483,920.96` (`639.7 MWh`) (**+161,959.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.42 | 11.90 | -31.7% |
| QLD1 | 14.57 | 10.71 | -26.5% |
| SA1 | 26.56 | 18.74 | -29.4% |
| TAS1 | 14.55 | 11.81 | -18.8% |
| VIC1 | 16.67 | 13.09 | -21.5% |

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
