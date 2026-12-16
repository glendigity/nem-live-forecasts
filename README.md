# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T10:55:00+11:00`
- **Published (Sydney):** `2026-12-17T10:47:11.432740+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `43306fff28c1571d529e7903ddd322e77a79f755cc42ac0e6c85162741624a2c`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1055.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.27 | **96.67** | 82.9 / 96.0 / 113.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 68.57 | **79.03** | 67.5 / 77.6 / 95.5 | +0.0 MW | +0.0 MW |
| **SA1** | 17.98 | **0.66** | -22.2 / 2.8 / 17.4 | +0.0 MW | +100.0 MW |
| **TAS1** | -6.94 | **-7.80** | -11.8 / -7.9 / -3.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.62 | **-7.01** | -13.6 / -6.5 / -2.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2205` (`v3`: 825 · `v4`: 1380)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,127,203.30` vs AEMO Baseline `A$934,985.38` (**+192,217.92**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,110,801.10` vs AEMO Baseline `A$918,078.36` (**+192,722.74**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,129.44` vs AEMO Baseline `A$32,900.39` (**-4,770.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,133,096.47` (`290.8 MWh`) vs AEMO Baseline `A$934,757.86` (`241.3 MWh`) (**+198,338.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.10 | 11.15 | -30.7% |
| QLD1 | 13.62 | 10.05 | -26.2% |
| SA1 | 47.12 | 39.74 | -15.7% |
| TAS1 | 14.65 | 12.30 | -16.1% |
| VIC1 | 16.47 | 13.23 | -19.7% |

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
