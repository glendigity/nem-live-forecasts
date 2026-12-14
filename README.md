# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T04:10:00+11:00`
- **Published (Sydney):** `2026-12-15T04:02:08.776240+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `a10897f9cb89d8b63fee973315e93fe5846811c73ceab5fcdb496503c080c56e`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-0410.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 152.50 | **142.81** | 131.4 / 143.4 / 152.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 108.06 | **109.72** | 102.6 / 109.7 / 116.9 | +0.0 MW | +0.0 MW |
| **SA1** | 133.00 | **130.96** | 119.1 / 130.8 / 143.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 117.56 | **114.51** | 106.4 / 114.7 / 122.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 130.50 | **124.65** | 114.5 / 125.0 / 133.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1884` (`v3`: 825 · `v4`: 1059)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$629,345.18` vs AEMO Baseline `A$469,635.26` (**+159,709.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$615,280.70` vs AEMO Baseline `A$455,362.64` (**+159,918.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$22,178.69` vs AEMO Baseline `A$24,000.78` (**-1,822.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$646,417.14` (`569.5 MWh`) vs AEMO Baseline `A$483,201.18` (`540.3 MWh`) (**+163,215.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.29 | 11.79 | -31.8% |
| QLD1 | 14.38 | 10.61 | -26.2% |
| SA1 | 26.18 | 18.47 | -29.4% |
| TAS1 | 14.40 | 11.71 | -18.7% |
| VIC1 | 16.45 | 12.93 | -21.4% |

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
