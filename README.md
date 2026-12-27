# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T14:25:00+11:00`
- **Published (Sydney):** `2026-12-27T14:17:26.158556+11:00` (**`+154s`** before interval start)
- **SHA-256 Digest:** `ea296c4b22ecfad44ae81fc6ee5b247b99017137c8559eb77dc7def6bb713eda`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-1425.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 1.28 | **7.25** | -0.3 / 6.4 / 17.6 | +0.0 MW | -100.0 MW |
| **QLD1** | 1.04 | **3.66** | -2.3 / 3.1 / 11.7 | -100.0 MW | +0.0 MW |
| **SA1** | -16.00 | **-0.63** | -15.0 / -2.9 / 20.3 | +0.0 MW | -100.0 MW |
| **TAS1** | 34.20 | **16.74** | -6.9 / 17.0 / 40.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 32.01 | **13.49** | -2.6 / 13.5 / 29.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4996` (`v3`: 825 · `v4`: 1516 · `v5`: 2655)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,022,434.71` vs AEMO Baseline `A$1,677,636.93` (**+344,797.78**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,985,998.52` vs AEMO Baseline `A$1,643,117.42` (**+342,881.10**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,649.90` vs AEMO Baseline `A$56,093.00` (**-6,443.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,037,432.24` (`575.1 MWh`) vs AEMO Baseline `A$1,699,122.43` (`375.6 MWh`) (**+338,309.81**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.53 | 9.42 | -24.8% |
| QLD1 | 10.61 | 7.93 | -25.2% |
| SA1 | 28.34 | 23.49 | -17.1% |
| TAS1 | 19.20 | 13.25 | -31.0% |
| VIC1 | 22.91 | 16.48 | -28.1% |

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
