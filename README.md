# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T18:50:00+11:00`
- **Published (Sydney):** `2026-12-14T18:42:18.579865+11:00` (**`+162s`** before interval start)
- **SHA-256 Digest:** `50c9ee9a409cfc6c993e997ef478ebfd46b96e3cdab222d1fc1f06be77a8c11f`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1850.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 140.00 | **140.55** | 126.0 / 140.5 / 155.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 130.87 | **141.94** | 128.8 / 140.7 / 159.2 | +0.0 MW | +0.0 MW |
| **SA1** | 101.02 | **124.15** | 92.3 / 120.3 / 168.3 | -100.0 MW | +0.0 MW |
| **TAS1** | 108.17 | **110.52** | 87.6 / 111.1 / 131.6 | +0.0 MW | -100.0 MW |
| **VIC1** | 137.28 | **138.23** | 105.6 / 138.4 / 170.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1775` (`v3`: 825 · `v4`: 950)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$618,707.13` vs AEMO Baseline `A$442,155.48` (**+176,551.64**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$604,850.98` vs AEMO Baseline `A$428,341.19` (**+176,509.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$20,879.50` vs AEMO Baseline `A$22,724.80` (**-1,845.30**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$653,720.58` (`678.4 MWh`) vs AEMO Baseline `A$492,062.11` (`786.6 MWh`) (**+161,658.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.75 | 12.07 | -32.0% |
| QLD1 | 14.96 | 10.92 | -27.0% |
| SA1 | 26.89 | 19.08 | -29.1% |
| TAS1 | 14.89 | 12.02 | -19.3% |
| VIC1 | 17.01 | 13.30 | -21.8% |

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
