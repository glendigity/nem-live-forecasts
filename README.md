# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T06:50:00+11:00`
- **Published (Sydney):** `2026-12-14T06:43:08.164271+11:00` (**`+112s`** before interval start)
- **SHA-256 Digest:** `d5c9f658f961a6640a1a0e0761d7e7621cef677de9f1e5961be2ac523db50997`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0650.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 146.81 | **144.68** | 130.0 / 144.6 / 159.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 116.49 | **118.76** | 107.6 / 119.0 / 129.0 | +0.0 MW | +0.0 MW |
| **SA1** | 127.63 | **131.70** | 120.1 / 131.2 / 144.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 107.57 | **107.47** | 99.5 / 107.5 / 115.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 121.14 | **121.62** | 110.6 / 121.8 / 131.6 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1640` (`v3`: 825 · `v4`: 815)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$634,868.36` vs AEMO Baseline `A$498,153.79` (**+136,714.56**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$622,190.54` vs AEMO Baseline `A$485,876.88` (**+136,313.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$18,333.73` vs AEMO Baseline `A$20,185.99` (**-1,852.27**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$581,885.05` (`64.9 MWh`) vs AEMO Baseline `A$453,830.43` (`109.6 MWh`) (**+128,054.63**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.97 | 11.15 | -20.2% |
| QLD1 | 14.36 | 10.71 | -25.4% |
| SA1 | 27.57 | 19.22 | -30.3% |
| TAS1 | 13.96 | 12.03 | -13.8% |
| VIC1 | 17.40 | 13.64 | -21.6% |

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
