# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T05:50:00+11:00`
- **Published (Sydney):** `2026-12-15T05:42:10.184302+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `c44e4bdfac1774b9186a7cba64bd64a1ed7d27756e2e33b7736ac40d7d2f4d80`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-0550.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 153.49 | **150.03** | 139.0 / 150.3 / 160.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 118.75 | **123.86** | 116.0 / 123.6 / 132.4 | +0.0 MW | +100.0 MW |
| **SA1** | 135.04 | **138.00** | 126.7 / 137.6 / 150.8 | +100.0 MW | +0.0 MW |
| **TAS1** | 123.20 | **122.62** | 115.0 / 122.7 / 130.2 | +100.0 MW | +0.0 MW |
| **VIC1** | 134.19 | **132.52** | 121.8 / 132.6 / 142.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1901` (`v3`: 825 · `v4`: 1076)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$629,345.18` vs AEMO Baseline `A$472,567.19` (**+156,778.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$615,280.70` vs AEMO Baseline `A$458,269.56` (**+157,011.14**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$22,765.62` vs AEMO Baseline `A$24,586.66` (**-1,821.03**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$647,621.48` (`569.5 MWh`) vs AEMO Baseline `A$483,530.92` (`513.2 MWh`) (**+164,090.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.20 | 11.73 | -31.8% |
| QLD1 | 14.27 | 10.55 | -26.1% |
| SA1 | 26.00 | 18.34 | -29.4% |
| TAS1 | 14.30 | 11.64 | -18.6% |
| VIC1 | 16.34 | 12.85 | -21.4% |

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
