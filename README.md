# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T06:50:00+11:00`
- **Published (Sydney):** `2026-12-12T06:42:08.586344+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `9ea7872560e0cda074cfb96491607d4e09881fb86cddb4555ba1ef65025c7f59`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0650.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 122.21 | **108.83** | 90.8 / 109.7 / 124.5 | +0.0 MW | +100.0 MW |
| **QLD1** | 120.39 | **113.47** | 95.3 / 114.0 / 129.7 | +0.0 MW | +0.0 MW |
| **SA1** | 138.00 | **136.23** | 108.6 / 137.9 / 158.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.18 | **74.68** | 68.8 / 74.5 / 81.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 34.07 | **52.28** | 34.7 / 49.7 / 76.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1082` (`v3`: 825 · `v4`: 257)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$428,581.37` vs AEMO Baseline `A$339,364.11` (**+89,217.26**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$419,891.11` vs AEMO Baseline `A$330,987.71` (**+88,903.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,655.84` vs AEMO Baseline `A$10,679.58` (**-1,023.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$379,389.75` (`39.8 MWh`) vs AEMO Baseline `A$302,237.82` (`120.0 MWh`) (**+77,151.93**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.61 | 11.87 | -12.8% |
| QLD1 | 14.65 | 11.35 | -22.5% |
| SA1 | 24.82 | 16.68 | -32.8% |
| TAS1 | 13.54 | 10.65 | -21.3% |
| VIC1 | 17.41 | 13.09 | -24.8% |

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
