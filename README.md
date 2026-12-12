# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T13:45:00+11:00`
- **Published (Sydney):** `2026-12-12T13:38:12.191820+11:00` (**`+108s`** before interval start)
- **SHA-256 Digest:** `afbb68deed33d2379b62fbd63dca853fdda5723a95343a10fb87f80d6742454e`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1345.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 86.71 | **83.53** | 67.0 / 84.6 / 97.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 86.12 | **86.11** | 74.2 / 86.2 / 97.9 | +0.0 MW | +0.0 MW |
| **SA1** | 70.49 | **44.79** | -21.3 / 47.4 / 106.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -46.67 | **-16.47** | -47.5 / -15.3 / 12.1 | -100.0 MW | -100.0 MW |
| **VIC1** | -44.35 | **-12.68** | -44.3 / -10.6 / 12.5 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1157` (`v3`: 825 · `v4`: 332)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$413,710.79` vs AEMO Baseline `A$342,139.58` (**+71,571.21**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$404,424.70` vs AEMO Baseline `A$333,372.35` (**+71,052.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$10,165.99` vs AEMO Baseline `A$11,248.71` (**-1,082.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$419,717.67` (`430.2 MWh`) vs AEMO Baseline `A$340,152.18` (`365.0 MWh`) (**+79,565.49**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.23 | 11.42 | -13.7% |
| QLD1 | 14.13 | 10.95 | -22.5% |
| SA1 | 24.15 | 16.61 | -31.2% |
| TAS1 | 13.12 | 10.33 | -21.3% |
| VIC1 | 16.84 | 12.62 | -25.0% |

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
