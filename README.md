# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T16:45:00+11:00`
- **Published (Sydney):** `2026-12-14T16:37:07.948319+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `c3649f4485f6f3ec5a8271ff252fbe0dc4b94c3b8705a7eca33d5e0dd4b7b4f4`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1645.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 344.64 | **212.68** | 127.7 / 204.8 / 331.6 | +100.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **129.48** | 100.4 / 126.3 / 169.1 | +0.0 MW | -100.0 MW |
| **SA1** | 229.00 | **217.23** | 164.0 / 220.8 / 259.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 40.06 | **37.65** | 25.2 / 38.5 / 47.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 25.13 | **26.74** | 16.4 / 26.3 / 38.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1751` (`v3`: 825 · `v4`: 926)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$621,578.61` vs AEMO Baseline `A$468,985.01` (**+152,593.61**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$607,905.80` vs AEMO Baseline `A$455,537.38` (**+152,368.42**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$20,549.27` vs AEMO Baseline `A$22,398.25` (**-1,848.98**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$637,159.36` (`643.1 MWh`) vs AEMO Baseline `A$487,508.02` (`582.3 MWh`) (**+149,651.34**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.15 | 11.87 | -30.8% |
| QLD1 | 14.68 | 10.91 | -25.7% |
| SA1 | 27.09 | 19.18 | -29.2% |
| TAS1 | 14.80 | 12.00 | -18.9% |
| VIC1 | 16.96 | 13.29 | -21.7% |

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
