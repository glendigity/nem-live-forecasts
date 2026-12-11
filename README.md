# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T00:30:00+11:00`
- **Published (Sydney):** `2026-12-12T00:22:09.395213+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `d53ab6f4efdc22d745ef299aed3fd0d9f0128313b585eaf2aa1a4bb57854e779`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0030.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.67 | **206.98** | 171.0 / 205.7 / 245.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 141.80 | **191.80** | 159.5 / 190.3 / 226.2 | +0.0 MW | -100.0 MW |
| **SA1** | 120.44 | **149.67** | 126.2 / 147.6 / 178.5 | +0.0 MW | -100.0 MW |
| **TAS1** | 81.86 | **86.34** | 73.6 / 86.0 / 100.0 | +0.0 MW | -100.0 MW |
| **VIC1** | 89.16 | **97.49** | 81.2 / 97.1 / 114.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1006` (`v3`: 825 · `v4`: 181)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$392,840.12` vs AEMO Baseline `A$288,675.53` (**+104,164.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$384,515.01` vs AEMO Baseline `A$280,754.88` (**+103,760.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,111.10` vs AEMO Baseline `A$9,921.77` (**-810.67**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$358,419.22` (`302.1 MWh`) vs AEMO Baseline `A$287,259.45` (`480.6 MWh`) (**+71,159.77**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.36 | 11.68 | -12.5% |
| QLD1 | 13.94 | 10.97 | -21.3% |
| SA1 | 25.12 | 16.97 | -32.4% |
| TAS1 | 13.41 | 10.45 | -22.1% |
| VIC1 | 17.47 | 12.99 | -25.6% |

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
