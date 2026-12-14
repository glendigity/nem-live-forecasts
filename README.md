# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T05:55:00+11:00`
- **Published (Sydney):** `2026-12-15T05:47:09.305242+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `0a30e1bdeb3ffba31dc0811684344d7d6ab8ba7993ec960cbb10ef4d66ae0a22`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-0555.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 154.05 | **148.96** | 137.9 / 149.3 / 159.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 118.43 | **122.33** | 114.6 / 122.2 / 130.6 | +0.0 MW | +0.0 MW |
| **SA1** | 138.00 | **139.39** | 127.7 / 138.9 / 152.7 | +100.0 MW | +100.0 MW |
| **TAS1** | 124.58 | **122.73** | 114.9 / 122.8 / 130.3 | +100.0 MW | +0.0 MW |
| **VIC1** | 136.55 | **133.15** | 122.1 / 133.2 / 143.9 | +0.0 MW | +0.0 MW |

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
