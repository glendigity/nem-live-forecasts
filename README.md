# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T04:35:00+11:00`
- **Published (Sydney):** `2026-12-13T04:27:12.830094+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `766a975e717cd498e7623ca45e967b095105bb1cae18dd1a857fd15889caf16b`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0435.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 200.52 | **173.97** | 153.3 / 175.0 / 192.0 | +0.0 MW | +100.0 MW |
| **QLD1** | 179.49 | **171.54** | 154.8 / 171.6 / 187.7 | +100.0 MW | +100.0 MW |
| **SA1** | 170.44 | **162.29** | 144.8 / 162.8 / 177.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 158.71 | **144.01** | 119.3 / 145.1 / 165.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 177.43 | **162.56** | 145.0 / 163.4 / 177.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1326` (`v3`: 825 · `v4`: 501)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$557,497.01` vs AEMO Baseline `A$444,252.30` (**+113,244.71**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$546,995.98` vs AEMO Baseline `A$434,263.40` (**+112,732.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$13,298.99` vs AEMO Baseline `A$14,748.97` (**-1,449.98**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$518,634.74` (`223.0 MWh`) vs AEMO Baseline `A$410,468.75` (`243.8 MWh`) (**+108,165.98**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.12 | 11.64 | -17.6% |
| QLD1 | 14.92 | 11.15 | -25.3% |
| SA1 | 28.37 | 20.41 | -28.1% |
| TAS1 | 14.46 | 12.40 | -14.3% |
| VIC1 | 18.37 | 14.45 | -21.4% |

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
