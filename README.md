# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T16:10:00+11:00`
- **Published (Sydney):** `2026-12-09T16:03:27.638270+11:00` (**`+93s`** before interval start)
- **SHA-256 Digest:** `2c4777f21d36fb1957f4cdeed2da6ef256e8a91d28b16c88d12195ab6d692ec9`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1610.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -10.50 | **-5.14** | -13.3 / -5.9 / 5.8 | +0.0 MW | -100.0 MW |
| **QLD1** | 0.01 | **53.62** | -0.3 / 50.1 / 118.2 | -100.0 MW | -100.0 MW |
| **SA1** | -129.00 | **-76.49** | -125.5 / -71.4 / -43.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -2.09 | **-1.60** | -4.9 / -1.7 / 1.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -64.55 | **-63.22** | -73.0 / -62.7 / -54.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `330`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$120,554.77` vs AEMO Baseline `A$100,443.64` (**+20,111.13**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$117,649.56` vs AEMO Baseline `A$97,963.99` (**+19,685.57**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,553.85` vs AEMO Baseline `A$2,924.10` (**-370.25**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$122,753.50` (`720.0 MWh`) vs AEMO Baseline `A$99,006.72` (`718.2 MWh`) (**+23,746.78**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 9.73 | 9.11 | -6.4% |
| QLD1 | 9.49 | 7.55 | -20.4% |
| SA1 | 17.15 | 12.48 | -27.2% |
| TAS1 | 15.50 | 11.98 | -22.7% |
| VIC1 | 13.95 | 9.82 | -29.6% |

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
