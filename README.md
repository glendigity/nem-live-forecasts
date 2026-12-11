# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T03:05:00+11:00`
- **Published (Sydney):** `2026-12-12T02:57:10.587180+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `5116f4f0ffaac74f7772dc8dee77ef6ccab1353fa493c38a14165777e1d59048`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0305.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.67 | **162.15** | 150.4 / 162.6 / 172.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 153.04 | **158.64** | 148.1 / 158.3 / 170.0 | +0.0 MW | +0.0 MW |
| **SA1** | 128.16 | **145.78** | 127.7 / 144.3 / 167.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 91.80 | **105.47** | 91.6 / 104.5 / 122.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 99.36 | **112.31** | 96.7 / 111.9 / 128.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1035` (`v3`: 825 · `v4`: 210)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$408,365.91` vs AEMO Baseline `A$307,539.31` (**+100,826.60**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$399,939.85` vs AEMO Baseline `A$299,443.66` (**+100,496.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,300.25` vs AEMO Baseline `A$10,205.09` (**-904.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$368,326.05` (`209.3 MWh`) vs AEMO Baseline `A$291,751.73` (`374.4 MWh`) (**+76,574.32**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.63 | 11.96 | -12.2% |
| QLD1 | 14.33 | 11.29 | -21.2% |
| SA1 | 24.99 | 16.88 | -32.5% |
| TAS1 | 13.55 | 10.60 | -21.7% |
| VIC1 | 17.55 | 13.15 | -25.1% |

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
