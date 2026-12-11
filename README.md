# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T02:15:00+11:00`
- **Published (Sydney):** `2026-12-12T02:07:44.424149+11:00` (**`+136s`** before interval start)
- **SHA-256 Digest:** `21b437ee8cf6c5fbcdc81d6d56410ad528dd22fc88c4019546a97912b4a04f3b`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0215.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.67 | **163.65** | 151.6 / 164.0 / 174.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 154.35 | **160.67** | 149.9 / 160.5 / 171.9 | +0.0 MW | +0.0 MW |
| **SA1** | 170.72 | **164.58** | 127.2 / 166.2 / 197.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.88 | **79.84** | 72.1 / 78.4 / 92.4 | +0.0 MW | -100.0 MW |
| **VIC1** | 79.72 | **89.81** | 78.8 / 88.5 / 104.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1030` (`v3`: 825 · `v4`: 205)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$406,956.56` vs AEMO Baseline `A$307,151.00` (**+99,805.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$398,539.78` vs AEMO Baseline `A$299,072.02` (**+99,467.76**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,262.16` vs AEMO Baseline `A$10,143.84` (**-881.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$359,515.65` (`219.3 MWh`) vs AEMO Baseline `A$287,533.47` (`375.7 MWh`) (**+71,982.18**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.67 | 12.00 | -12.2% |
| QLD1 | 14.31 | 11.30 | -21.0% |
| SA1 | 25.02 | 16.88 | -32.5% |
| TAS1 | 13.44 | 10.52 | -21.7% |
| VIC1 | 17.45 | 13.07 | -25.1% |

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
