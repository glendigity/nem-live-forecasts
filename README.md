# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T21:35:00+11:00`
- **Published (Sydney):** `2026-12-17T21:27:13.100624+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `eb4e7dd5b37537c3128b8c9fa394add0e71c9c5ba5f84f2f03a44c5a9dcba402`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-2135.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 200.75 | **172.15** | 148.1 / 172.6 / 195.2 | +0.0 MW | +100.0 MW |
| **QLD1** | 180.84 | **172.14** | 150.7 / 172.2 / 193.2 | +100.0 MW | +100.0 MW |
| **SA1** | 140.16 | **127.08** | 102.3 / 128.2 / 148.1 | +100.0 MW | +100.0 MW |
| **TAS1** | 90.08 | **89.67** | 82.9 / 89.7 / 96.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 43.33 | **53.45** | 39.5 / 52.1 / 70.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2328` (`v3`: 825 · `v4`: 1503)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,146,375.28` vs AEMO Baseline `A$911,307.34` (**+235,067.94**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,129,113.57` vs AEMO Baseline `A$893,678.76` (**+235,434.81**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,966.07` vs AEMO Baseline `A$33,748.40` (**-4,782.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,146,440.98` (`494.2 MWh`) vs AEMO Baseline `A$948,942.00` (`675.0 MWh`) (**+197,498.98**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.68 | 11.45 | -31.4% |
| QLD1 | 14.74 | 10.74 | -27.1% |
| SA1 | 44.92 | 37.83 | -15.8% |
| TAS1 | 15.89 | 12.24 | -22.9% |
| VIC1 | 16.06 | 12.88 | -19.8% |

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
