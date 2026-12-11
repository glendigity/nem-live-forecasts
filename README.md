# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T08:20:00+11:00`
- **Published (Sydney):** `2026-12-12T08:12:07.792842+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `55ac72e1bafa776b819b416e6a2b914ce02fbd6e695828280d81f5b087cebb9c`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0820.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 64.44 | **65.44** | 55.2 / 65.4 / 76.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 55.88 | **57.08** | 48.4 / 56.9 / 66.3 | +0.0 MW | +0.0 MW |
| **SA1** | 170.70 | **171.69** | 50.7 / 172.3 / 295.2 | +85.0 MW | +100.0 MW |
| **TAS1** | 26.55 | **34.06** | 18.4 / 30.1 / 62.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 25.13 | **20.30** | 6.3 / 21.0 / 32.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1099` (`v3`: 825 · `v4`: 274)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$425,249.74` vs AEMO Baseline `A$343,951.53` (**+81,298.21**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$416,414.49` vs AEMO Baseline `A$335,544.30` (**+80,870.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,829.98` vs AEMO Baseline `A$10,875.46` (**-1,045.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$380,355.83` (`99.9 MWh`) vs AEMO Baseline `A$304,534.21` (`86.6 MWh`) (**+75,821.62**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.61 | 11.77 | -13.5% |
| QLD1 | 14.57 | 11.25 | -22.8% |
| SA1 | 24.79 | 16.84 | -32.1% |
| TAS1 | 13.44 | 10.58 | -21.3% |
| VIC1 | 17.34 | 13.05 | -24.8% |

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
