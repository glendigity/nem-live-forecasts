# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T15:55:00+11:00`
- **Published (Sydney):** `2026-12-14T15:47:11.884638+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `69f2da44893dc32f78b8b080203cf25567c0fb448b0f29d7510b735ad7ed0830`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1555.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 632.77 | **187.11** | 73.5 / 169.4 / 396.6 | +100.0 MW | +100.0 MW |
| **QLD1** | 41.08 | **73.98** | 42.1 / 70.4 / 117.0 | -100.0 MW | -100.0 MW |
| **SA1** | 180.00 | **193.35** | 155.3 / 190.5 / 242.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 40.05 | **23.61** | -1.1 / 22.6 / 52.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 22.69 | **20.89** | 2.6 / 20.9 / 38.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1739` (`v3`: 825 · `v4`: 914)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$623,802.12` vs AEMO Baseline `A$483,711.51` (**+140,090.62**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$610,270.26` vs AEMO Baseline `A$470,438.88` (**+139,831.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$20,416.09` vs AEMO Baseline `A$22,279.10` (**-1,863.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$615,202.20` (`563.4 MWh`) vs AEMO Baseline `A$475,022.43` (`454.4 MWh`) (**+140,179.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.36 | 11.32 | -21.2% |
| QLD1 | 14.47 | 10.83 | -25.2% |
| SA1 | 27.16 | 19.16 | -29.5% |
| TAS1 | 14.59 | 12.01 | -17.7% |
| VIC1 | 17.02 | 13.33 | -21.7% |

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
