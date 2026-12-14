# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T02:20:00+11:00`
- **Published (Sydney):** `2026-12-15T02:13:12.945597+11:00` (**`+108s`** before interval start)
- **SHA-256 Digest:** `7c798600c592f5285672726cab4c96c38a7378dc275e91d7ff5398445b02646f`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-0220.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 148.81 | **144.78** | 135.4 / 144.8 / 154.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 114.73 | **115.31** | 108.5 / 115.3 / 122.2 | +0.0 MW | +0.0 MW |
| **SA1** | 130.65 | **136.87** | 127.8 / 135.8 / 149.3 | +100.0 MW | +0.0 MW |
| **TAS1** | 117.16 | **118.26** | 111.8 / 118.1 / 125.4 | +100.0 MW | +0.0 MW |
| **VIC1** | 130.50 | **130.76** | 122.8 / 130.6 / 139.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1862` (`v3`: 825 · `v4`: 1037)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$627,208.19` vs AEMO Baseline `A$460,030.45` (**+167,177.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$613,160.38` vs AEMO Baseline `A$445,832.83` (**+167,327.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$21,784.66` vs AEMO Baseline `A$23,608.18` (**-1,823.52**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$645,036.19` (`587.6 MWh`) vs AEMO Baseline `A$482,614.57` (`621.7 MWh`) (**+162,421.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.37 | 11.86 | -31.7% |
| QLD1 | 14.48 | 10.67 | -26.3% |
| SA1 | 26.43 | 18.65 | -29.4% |
| TAS1 | 14.49 | 11.77 | -18.7% |
| VIC1 | 16.59 | 13.04 | -21.4% |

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
