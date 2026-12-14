# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T21:45:00+11:00`
- **Published (Sydney):** `2026-12-14T21:37:11.172967+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `0780d51e000388ec03bfd48f437bb243e3a9fde349f379fa43eeeb00ef29b76f`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-2145.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 135.93 | **138.09** | 128.6 / 137.7 / 149.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 117.12 | **126.45** | 117.9 / 125.8 / 136.7 | +0.0 MW | +0.0 MW |
| **SA1** | 120.97 | **124.59** | 114.9 / 124.1 / 135.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 99.85 | **100.45** | 91.4 / 100.5 / 109.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 111.63 | **111.00** | 101.1 / 111.0 / 120.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1811` (`v3`: 825 · `v4`: 986)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$616,137.81` vs AEMO Baseline `A$432,697.16` (**+183,440.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$602,190.00` vs AEMO Baseline `A$418,732.87` (**+183,457.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$21,330.24` vs AEMO Baseline `A$23,168.11` (**-1,837.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$645,605.85` (`696.0 MWh`) vs AEMO Baseline `A$482,520.80` (`874.7 MWh`) (**+163,085.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.63 | 12.01 | -31.9% |
| QLD1 | 14.78 | 10.84 | -26.7% |
| SA1 | 27.01 | 19.04 | -29.5% |
| TAS1 | 14.73 | 11.94 | -18.9% |
| VIC1 | 16.89 | 13.25 | -21.6% |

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
