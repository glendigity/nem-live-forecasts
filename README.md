# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T07:35:00+11:00`
- **Published (Sydney):** `2026-12-17T07:27:28.788520+11:00` (**`+152s`** before interval start)
- **SHA-256 Digest:** `1bb3cccf63c9c1be918a8d4822cc0b6a30fd2879b337fa60860797db4267921c`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0735.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.71 | **75.21** | 61.8 / 76.0 / 86.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 75.83 | **69.80** | 57.7 / 70.3 / 80.2 | +0.0 MW | +100.0 MW |
| **SA1** | 50.89 | **49.08** | 32.1 / 48.1 / 69.0 | +0.0 MW | -100.0 MW |
| **TAS1** | 26.50 | **23.47** | 14.2 / 23.9 / 31.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -0.56 | **-0.04** | -5.7 / -0.2 / 6.1 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2163` (`v3`: 825 · `v4`: 1338)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,112,587.71` vs AEMO Baseline `A$911,381.80` (**+201,205.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,096,517.18` vs AEMO Baseline `A$894,910.20` (**+201,606.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$26,386.33` vs AEMO Baseline `A$30,967.42` (**-4,581.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,118,233.78` (`483.4 MWh`) vs AEMO Baseline `A$922,198.29` (`579.8 MWh`) (**+196,035.49**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.13 | 11.16 | -30.8% |
| QLD1 | 13.62 | 10.03 | -26.4% |
| SA1 | 47.60 | 40.07 | -15.8% |
| TAS1 | 14.64 | 12.18 | -16.8% |
| VIC1 | 16.74 | 13.43 | -19.7% |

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
