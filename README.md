# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T10:25:00+11:00`
- **Published (Sydney):** `2026-12-26T10:17:50.552758+11:00` (**`+130s`** before interval start)
- **SHA-256 Digest:** `731ecceae6e616ce66517b9228211244fd83580e61c8e7f3521877512e101b81`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-1025.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -8.18 | **-3.08** | -10.3 / -3.9 / 6.9 | -100.0 MW | +0.0 MW |
| **QLD1** | -7.32 | **-7.71** | -11.2 / -7.7 / -4.2 | +0.0 MW | +0.0 MW |
| **SA1** | -21.14 | **-16.70** | -23.9 / -17.4 / -7.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.10 | **31.34** | 5.2 / 31.5 / 59.4 | +0.0 MW | +100.0 MW |
| **VIC1** | -16.43 | **-15.27** | -20.2 / -15.3 / -10.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4691` (`v3`: 825 · `v4`: 1516 · `v5`: 2350)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,932,169.52` vs AEMO Baseline `A$1,610,902.81` (**+321,266.71**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,898,309.28` vs AEMO Baseline `A$1,578,218.99` (**+320,090.30**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,305.68` vs AEMO Baseline `A$54,434.44` (**-6,128.75**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,946,597.22` (`450.2 MWh`) vs AEMO Baseline `A$1,632,638.63` (`431.9 MWh`) (**+313,958.59**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.91 | 9.65 | -25.3% |
| QLD1 | 10.94 | 8.16 | -25.4% |
| SA1 | 29.68 | 24.63 | -17.0% |
| TAS1 | 19.28 | 13.55 | -29.7% |
| VIC1 | 23.95 | 17.18 | -28.3% |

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
