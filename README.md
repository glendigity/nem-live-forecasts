# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T08:05:00+11:00`
- **Published (Sydney):** `2027-01-01T07:58:08.401025+11:00` (**`+112s`** before interval start)
- **SHA-256 Digest:** `71fddc5c6b0d4bbbee129a3fb34424227792188942ecbf28a79f7e6747cfb18c`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-0805.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -4.59 | **1.88** | -3.3 / 0.9 / 10.2 | -100.0 MW | +0.0 MW |
| **QLD1** | -4.08 | **-4.41** | -9.6 / -4.6 / 1.5 | +0.0 MW | +0.0 MW |
| **SA1** | -14.17 | **-12.06** | -18.8 / -12.3 / -4.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 50.14 | **7.42** | -29.6 / 5.8 / 53.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.42 | **-4.10** | -11.0 / -4.4 / 3.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6284` (`v3`: 825 · `v4`: 1516 · `v5`: 3943)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,507,773.78` vs AEMO Baseline `A$2,077,361.76` (**+430,412.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,460,936.87` vs AEMO Baseline `A$2,033,601.56` (**+427,335.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,893.32` vs AEMO Baseline `A$71,771.03` (**-8,877.71**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,520,980.94` (`134.5 MWh`) vs AEMO Baseline `A$2,103,875.87` (`307.8 MWh`) (**+417,105.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.87 | 9.16 | -22.8% |
| QLD1 | 10.88 | 8.09 | -25.6% |
| SA1 | 26.35 | 21.41 | -18.8% |
| TAS1 | 19.38 | 13.48 | -30.4% |
| VIC1 | 22.51 | 16.17 | -28.2% |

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
