# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T19:30:00+11:00`
- **Published (Sydney):** `2026-12-14T19:22:26.358080+11:00` (**`+154s`** before interval start)
- **SHA-256 Digest:** `d4fb7e66e62851f95b0bcb46f7905851e43897b91270d3aa75929fcb5f3771ba`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1930.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 152.79 | **148.09** | 137.4 / 148.2 / 158.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 139.40 | **146.00** | 136.2 / 145.3 / 157.9 | +0.0 MW | +0.0 MW |
| **SA1** | 117.14 | **141.67** | 121.4 / 139.4 / 168.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 99.73 | **105.74** | 97.8 / 104.6 / 117.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 108.29 | **116.37** | 104.3 / 115.4 / 131.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1781` (`v3`: 825 · `v4`: 956)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$612,131.15` vs AEMO Baseline `A$433,797.39` (**+178,333.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$598,216.67` vs AEMO Baseline `A$419,899.77` (**+178,316.90**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$21,131.67` vs AEMO Baseline `A$22,972.08` (**-1,840.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$648,498.78` (`732.2 MWh`) vs AEMO Baseline `A$487,183.17` (`863.4 MWh`) (**+161,315.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.71 | 12.05 | -31.9% |
| QLD1 | 14.94 | 10.90 | -27.1% |
| SA1 | 26.83 | 19.05 | -29.0% |
| TAS1 | 14.86 | 12.03 | -19.0% |
| VIC1 | 17.04 | 13.35 | -21.7% |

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
