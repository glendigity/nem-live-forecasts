# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T13:50:00+11:00`
- **Published (Sydney):** `2026-12-14T13:42:12.930756+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `74b5a18f021af16ef84424c36dbd4694b698e0b0e38aa1bbbd77535b77f6f2ff`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 0.01 | **60.94** | 9.8 / 63.8 / 100.3 | -100.0 MW | -100.0 MW |
| **QLD1** | 0.01 | **48.44** | 6.6 / 51.3 / 80.5 | -100.0 MW | -100.0 MW |
| **SA1** | 228.00 | **184.72** | 103.7 / 192.9 / 245.4 | +0.0 MW | -100.0 MW |
| **TAS1** | 73.05 | **4.81** | -21.5 / 3.0 / 39.7 | +0.0 MW | +100.0 MW |
| **VIC1** | 0.00 | **-0.93** | -10.5 / -0.5 / 7.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1718` (`v3`: 825 · `v4`: 893)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$625,980.23` vs AEMO Baseline `A$500,494.30` (**+125,485.93**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$612,733.17` vs AEMO Baseline `A$487,481.48` (**+125,251.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$20,204.74` vs AEMO Baseline `A$22,065.93` (**-1,861.18**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$613,614.66` (`384.4 MWh`) vs AEMO Baseline `A$483,628.10` (`248.4 MWh`) (**+129,986.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.86 | 11.01 | -20.6% |
| QLD1 | 14.23 | 10.72 | -24.7% |
| SA1 | 27.07 | 18.92 | -30.1% |
| TAS1 | 14.38 | 12.05 | -16.2% |
| VIC1 | 17.14 | 13.43 | -21.7% |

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
