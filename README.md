# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T16:15:00+11:00`
- **Published (Sydney):** `2026-12-09T16:08:24.782607+11:00` (**`+96s`** before interval start)
- **SHA-256 Digest:** `34b03b18616782e246a64d2d06c6e47f4b36e2a6bac080ccbe8e668561d607fc`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-1615.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -18.51 | **-11.16** | -19.6 / -12.2 / 1.0 | +0.0 MW | -100.0 MW |
| **QLD1** | 0.01 | **21.05** | -4.8 / 14.3 / 69.4 | +0.0 MW | -100.0 MW |
| **SA1** | -129.00 | **-73.94** | -121.3 / -67.9 / -44.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -0.09 | **0.34** | -3.0 / 0.3 / 3.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -60.00 | **-59.15** | -68.8 / -58.5 / -51.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `336`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$118,577.34` vs AEMO Baseline `A$98,151.56` (**+20,425.78**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$115,609.39` vs AEMO Baseline `A$95,580.24` (**+20,029.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,647.30` vs AEMO Baseline `A$3,019.28` (**-371.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$123,187.65` (`777.9 MWh`) vs AEMO Baseline `A$99,176.24` (`802.7 MWh`) (**+24,011.41**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.00 | 9.41 | -5.9% |
| QLD1 | 9.86 | 7.62 | -22.8% |
| SA1 | 17.05 | 12.68 | -25.6% |
| TAS1 | 15.22 | 11.78 | -22.6% |
| VIC1 | 13.80 | 9.75 | -29.4% |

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
