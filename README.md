# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-16T23:20:00+11:00`
- **Published (Sydney):** `2026-12-16T23:12:11.734132+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `88f3ceadb16798b06137250381a8cfbe7142d1cc364719316616e90aa46c3a43`
- **DigiCert Timestamp Proof:** `receipts/20261216/seal-20261216-2320.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.67 | **132.01** | 115.7 / 132.1 / 148.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 133.04 | **132.76** | 117.0 / 132.9 / 148.7 | +0.0 MW | +0.0 MW |
| **SA1** | 320.50 | **311.78** | 225.3 / 309.5 / 406.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 85.41 | **148.90** | 91.9 / 134.0 / 248.3 | +12.7 MW | -100.0 MW |
| **VIC1** | 96.20 | **193.03** | 116.4 / 184.1 / 285.9 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-16 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2070` (`v3`: 825 · `v4`: 1245)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,105,152.94` vs AEMO Baseline `A$918,964.04` (**+186,188.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,089,473.88` vs AEMO Baseline `A$903,174.33` (**+186,299.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$25,779.61` vs AEMO Baseline `A$30,335.37` (**-4,555.76**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,068,737.21` (`389.6 MWh`) vs AEMO Baseline `A$870,227.04` (`349.6 MWh`) (**+198,510.17**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.42 | 11.38 | -30.7% |
| QLD1 | 13.96 | 10.24 | -26.6% |
| SA1 | 49.19 | 41.46 | -15.7% |
| TAS1 | 14.80 | 12.25 | -17.2% |
| VIC1 | 16.78 | 13.32 | -20.6% |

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
