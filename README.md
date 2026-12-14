# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T14:25:00+11:00`
- **Published (Sydney):** `2026-12-14T14:18:00.696960+11:00` (**`+120s`** before interval start)
- **SHA-256 Digest:** `87e073e92620147fb88bca16c7f8aa9c5c6ffc781f16429afb0d88b941b67150`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1425.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -7.78 | **31.60** | -2.8 / 29.3 / 71.7 | +0.0 MW | +0.0 MW |
| **QLD1** | -7.66 | **26.55** | -3.3 / 24.7 / 61.4 | -100.0 MW | +0.0 MW |
| **SA1** | 228.00 | **182.41** | 87.8 / 187.2 / 271.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.05 | **5.46** | -21.7 / 4.1 / 39.7 | +0.0 MW | +100.0 MW |
| **VIC1** | 0.00 | **-2.93** | -14.5 / -2.0 / 5.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1723` (`v3`: 825 · `v4`: 898)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$625,010.16` vs AEMO Baseline `A$491,248.01` (**+133,762.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$611,688.10` vs AEMO Baseline `A$478,135.18` (**+133,552.92**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$20,231.24` vs AEMO Baseline `A$22,092.50` (**-1,861.25**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$614,273.57` (`420.1 MWh`) vs AEMO Baseline `A$483,727.23` (`323.8 MWh`) (**+130,546.35**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.90 | 11.08 | -20.3% |
| QLD1 | 14.26 | 10.77 | -24.5% |
| SA1 | 27.08 | 18.94 | -30.1% |
| TAS1 | 14.50 | 12.05 | -16.9% |
| VIC1 | 17.10 | 13.40 | -21.6% |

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
