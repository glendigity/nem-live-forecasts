# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T18:10:00+11:00`
- **Published (Sydney):** `2026-12-12T18:02:09.698138+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `f46241a7079965a7f06fdc077e19ef347bf48113085a45ac2e11f8c5d27b7ec5`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-1810.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 150.01 | **174.03** | 150.1 / 172.2 / 203.9 | +0.0 MW | -100.0 MW |
| **QLD1** | 137.74 | **179.05** | 152.3 / 176.8 / 212.1 | +0.0 MW | -100.0 MW |
| **SA1** | 320.39 | **334.47** | 254.8 / 331.8 / 422.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 160.18 | **111.16** | 64.7 / 109.9 / 163.6 | +0.0 MW | +100.0 MW |
| **VIC1** | 189.98 | **156.67** | 99.0 / 154.2 / 222.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1210` (`v3`: 825 · `v4`: 385)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$411,458.52` vs AEMO Baseline `A$340,566.49` (**+70,892.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$401,581.05` vs AEMO Baseline `A$331,179.25` (**+70,401.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$11,232.58` vs AEMO Baseline `A$12,275.08` (**-1,042.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$432,509.37` (`732.2 MWh`) vs AEMO Baseline `A$337,526.82` (`545.3 MWh`) (**+94,982.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.30 | 11.33 | -14.8% |
| QLD1 | 14.31 | 10.91 | -23.7% |
| SA1 | 27.74 | 19.98 | -28.0% |
| TAS1 | 13.19 | 10.45 | -20.7% |
| VIC1 | 17.10 | 12.85 | -24.9% |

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
