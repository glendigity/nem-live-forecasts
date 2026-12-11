# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T23:15:00+11:00`
- **Published (Sydney):** `2026-12-11T23:07:12.152826+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `f8876fa17536884dde7303741cdea9937d027282d4fc7bfe5f22610161362e8e`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-2315.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.89 | **183.83** | 153.8 / 181.7 / 218.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 145.04 | **175.28** | 149.9 / 172.9 / 205.9 | +0.0 MW | -100.0 MW |
| **SA1** | 145.93 | **151.87** | 132.8 / 151.2 / 172.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 127.60 | **114.77** | 87.9 / 116.5 / 136.2 | +0.0 MW | +100.0 MW |
| **VIC1** | 138.54 | **127.97** | 101.5 / 128.8 / 151.3 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-11 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `995` (`v3`: 825 · `v4`: 170)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$392,886.53` vs AEMO Baseline `A$290,259.99` (**+102,626.54**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$384,636.41` vs AEMO Baseline `A$282,431.00` (**+102,205.41**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,089.77` vs AEMO Baseline `A$9,896.20` (**-806.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$361,100.38` (`283.1 MWh`) vs AEMO Baseline `A$287,024.64` (`446.2 MWh`) (**+74,075.74**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.97 | 11.58 | -10.7% |
| QLD1 | 13.64 | 10.89 | -20.2% |
| SA1 | 25.20 | 17.05 | -32.3% |
| TAS1 | 13.22 | 10.34 | -21.8% |
| VIC1 | 17.29 | 12.89 | -25.5% |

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
