# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T15:20:00+11:00`
- **Published (Sydney):** `2026-12-12T15:12:31.293050+11:00` (**`+149s`** before interval start)
- **SHA-256 Digest:** `81846bb96c303bed7db0c70c743442eba48c8dce2fb3fe7d3e053a4e5434aad1`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1520.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 108.51 | **109.44** | 93.0 / 110.3 / 123.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 99.00 | **100.11** | 89.9 / 100.0 / 110.9 | +0.0 MW | +0.0 MW |
| **SA1** | 186.66 | **212.23** | 134.8 / 208.9 / 301.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.94 | **7.76** | -9.9 / 3.1 / 41.3 | +0.0 MW | -100.0 MW |
| **VIC1** | -7.48 | **6.34** | -11.1 / 3.3 / 33.2 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1175` (`v3`: 825 · `v4`: 350)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$407,426.30` vs AEMO Baseline `A$341,462.52` (**+65,963.79**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$397,825.78` vs AEMO Baseline `A$332,425.28` (**+65,400.50**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$10,320.04` vs AEMO Baseline `A$11,403.58` (**-1,083.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$404,587.83` (`691.7 MWh`) vs AEMO Baseline `A$320,556.49` (`557.0 MWh`) (**+84,031.34**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.20 | 11.33 | -14.2% |
| QLD1 | 14.06 | 10.92 | -22.3% |
| SA1 | 24.67 | 17.06 | -30.9% |
| TAS1 | 12.99 | 10.21 | -21.4% |
| VIC1 | 16.64 | 12.46 | -25.1% |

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
