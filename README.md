# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T22:35:00+11:00`
- **Published (Sydney):** `2026-12-14T22:27:12.871662+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `72eab6a08cabf75f6445daf8f76ddb2ef413bfb6721a31c51bb609757b487d89`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-2235.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 135.19 | **132.26** | 122.3 / 132.3 / 142.2 | +100.0 MW | +100.0 MW |
| **QLD1** | 116.49 | **121.45** | 113.3 / 121.2 / 130.3 | +0.0 MW | +0.0 MW |
| **SA1** | 140.00 | **131.32** | 116.0 / 131.8 / 145.1 | +0.0 MW | +100.0 MW |
| **TAS1** | 111.74 | **105.08** | 94.5 / 105.7 / 113.6 | +100.0 MW | +100.0 MW |
| **VIC1** | 125.84 | **117.23** | 104.5 / 117.7 / 128.4 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1817` (`v3`: 825 · `v4`: 992)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$618,124.58` vs AEMO Baseline `A$436,731.55` (**+181,393.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$604,160.10` vs AEMO Baseline `A$422,733.93` (**+181,426.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$21,379.78` vs AEMO Baseline `A$23,217.11` (**-1,837.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$645,977.11` (`677.9 MWh`) vs AEMO Baseline `A$484,140.57` (`838.6 MWh`) (**+161,836.54**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.61 | 12.00 | -31.9% |
| QLD1 | 14.76 | 10.82 | -26.7% |
| SA1 | 26.94 | 19.00 | -29.5% |
| TAS1 | 14.71 | 11.92 | -18.9% |
| VIC1 | 16.87 | 13.23 | -21.5% |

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
