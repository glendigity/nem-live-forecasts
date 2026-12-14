# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T21:05:00+11:00`
- **Published (Sydney):** `2026-12-14T20:57:12.235060+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `2251c27534de598f4e4b7c76aae0cb494b5e80220a9737527eb35e9e60563bcd`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-2105.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 143.00 | **146.72** | 135.3 / 146.0 / 160.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 128.82 | **139.72** | 129.4 / 138.9 / 152.4 | +0.0 MW | +0.0 MW |
| **SA1** | 308.18 | **189.91** | 134.9 / 189.7 / 248.5 | +100.0 MW | +100.0 MW |
| **TAS1** | 93.66 | **95.00** | 90.0 / 94.8 / 100.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 104.70 | **107.70** | 100.0 / 107.4 / 116.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1799` (`v3`: 825 · `v4`: 974)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$616,137.81` vs AEMO Baseline `A$433,700.83` (**+182,436.98**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$602,190.00` vs AEMO Baseline `A$419,744.87` (**+182,445.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$21,282.51` vs AEMO Baseline `A$23,120.68` (**-1,838.17**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$649,669.51` (`696.0 MWh`) vs AEMO Baseline `A$491,075.85` (`867.1 MWh`) (**+158,593.67**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.64 | 12.01 | -31.9% |
| QLD1 | 14.83 | 10.85 | -26.8% |
| SA1 | 26.69 | 18.91 | -29.1% |
| TAS1 | 14.80 | 11.99 | -19.0% |
| VIC1 | 16.98 | 13.30 | -21.7% |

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
