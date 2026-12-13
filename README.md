# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T21:45:00+11:00`
- **Published (Sydney):** `2026-12-13T21:37:41.048739+11:00` (**`+139s`** before interval start)
- **SHA-256 Digest:** `d4d88d625c4278bc33aa43145c86637a82b033fbaa0a625a86450c240a63eb84`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-2145.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 177.75 | **158.73** | 140.4 / 159.3 / 175.6 | +100.0 MW | +100.0 MW |
| **QLD1** | 142.00 | **137.32** | 125.0 / 137.5 / 149.0 | +100.0 MW | +100.0 MW |
| **SA1** | 118.68 | **117.47** | 105.1 / 117.6 / 129.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.18 | **74.79** | 70.2 / 74.3 / 81.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 75.00 | **77.10** | 68.6 / 76.6 / 86.9 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1533` (`v3`: 825 · `v4`: 708)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$577,565.56` vs AEMO Baseline `A$449,125.46` (**+128,440.10**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$565,445.24` vs AEMO Baseline `A$437,328.96` (**+128,116.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,127.96` vs AEMO Baseline `A$18,861.58` (**-1,733.62**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$588,758.30` (`535.8 MWh`) vs AEMO Baseline `A$461,286.53` (`513.6 MWh`) (**+127,471.77**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.17 | 11.40 | -19.5% |
| QLD1 | 14.72 | 11.01 | -25.2% |
| SA1 | 28.68 | 20.04 | -30.1% |
| TAS1 | 14.19 | 12.20 | -14.0% |
| VIC1 | 17.93 | 14.06 | -21.5% |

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
