# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T21:25:00+11:00`
- **Published (Sydney):** `2026-12-09T21:17:08.343834+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `2b8fcb71f66e88e91be37465a289da69cd22613aa96cf11fb53770e1d237f167`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-2125.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 123.45 | **119.89** | 112.1 / 120.2 / 126.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 119.30 | **123.95** | 117.2 / 123.6 / 131.8 | +0.0 MW | +0.0 MW |
| **SA1** | 62.23 | **61.05** | 53.9 / 61.4 / 66.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 1.15 | **4.90** | 0.6 / 3.7 / 13.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 1.21 | **5.23** | 0.5 / 4.4 / 12.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `396`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$121,600.91` vs AEMO Baseline `A$102,411.06` (**+19,189.85**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$118,206.00` vs AEMO Baseline `A$99,456.40` (**+18,749.60**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$3,420.35` vs AEMO Baseline `A$3,962.51` (**-542.16**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$151,089.16` (`987.6 MWh`) vs AEMO Baseline `A$124,849.60` (`905.3 MWh`) (**+26,239.56**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.72 | 10.24 | -4.5% |
| QLD1 | 10.48 | 8.57 | -18.2% |
| SA1 | 18.50 | 12.97 | -29.9% |
| TAS1 | 13.87 | 10.94 | -21.1% |
| VIC1 | 14.41 | 11.38 | -21.1% |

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
