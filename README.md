# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T04:00:00+11:00`
- **Published (Sydney):** `2026-12-13T03:52:11.036664+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `1573901f1a7b56c8a092e0cd1306a47c66a7859d10bc8d5b9bde2ac93ef22f50`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0400.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 171.67 | **160.76** | 146.3 / 161.4 / 173.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 146.06 | **149.97** | 139.0 / 149.7 / 161.8 | +0.0 MW | +0.0 MW |
| **SA1** | 154.24 | **155.31** | 141.4 / 155.1 / 169.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 141.93 | **137.33** | 123.0 / 138.2 / 149.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 161.86 | **156.83** | 143.6 / 157.1 / 169.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1320` (`v3`: 825 · `v4`: 495)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$557,497.01` vs AEMO Baseline `A$444,252.30` (**+113,244.71**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$546,995.98` vs AEMO Baseline `A$434,263.40` (**+112,732.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$13,224.21` vs AEMO Baseline `A$14,674.19` (**-1,449.98**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$516,608.69` (`223.0 MWh`) vs AEMO Baseline `A$408,567.23` (`243.8 MWh`) (**+108,041.46**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.16 | 11.67 | -17.6% |
| QLD1 | 14.96 | 11.18 | -25.2% |
| SA1 | 28.46 | 20.46 | -28.1% |
| TAS1 | 14.51 | 12.44 | -14.3% |
| VIC1 | 18.44 | 14.50 | -21.4% |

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
