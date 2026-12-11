# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T01:05:00+11:00`
- **Published (Sydney):** `2026-12-12T00:57:10.000037+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `35ee0c47cf684852a8c35980d04404e8f6435bc7c63cd3cd0906c074e81dcad3`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0105.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.67 | **170.56** | 155.1 / 170.3 / 186.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 154.02 | **167.79** | 153.4 / 166.9 / 184.7 | +0.0 MW | +0.0 MW |
| **SA1** | 115.85 | **154.42** | 125.4 / 151.9 / 189.7 | +0.0 MW | -100.0 MW |
| **TAS1** | 74.20 | **86.66** | 74.0 / 85.0 / 104.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 79.72 | **96.11** | 80.2 / 94.7 / 115.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1012` (`v3`: 825 · `v4`: 187)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$394,021.95` vs AEMO Baseline `A$287,920.35` (**+106,101.61**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$385,680.17` vs AEMO Baseline `A$279,958.03` (**+105,722.14**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,145.10` vs AEMO Baseline `A$9,968.36` (**-823.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$357,472.45` (`300.7 MWh`) vs AEMO Baseline `A$286,293.14` (`502.3 MWh`) (**+71,179.32**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.43 | 11.74 | -12.6% |
| QLD1 | 14.03 | 11.02 | -21.4% |
| SA1 | 25.09 | 16.92 | -32.5% |
| TAS1 | 13.34 | 10.44 | -21.7% |
| VIC1 | 17.38 | 13.00 | -25.2% |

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
