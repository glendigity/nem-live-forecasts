# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T14:10:00+11:00`
- **Published (Sydney):** `2026-12-27T14:02:18.282953+11:00` (**`+162s`** before interval start)
- **SHA-256 Digest:** `ca31d4949357377a3e36d211f1df9a7b5a5edc737af77f2e2340635e9bf45d5b`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-1410.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 1.03 | **4.48** | -0.6 / 3.9 / 11.6 | -100.0 MW | +0.0 MW |
| **QLD1** | -0.13 | **-0.20** | -3.9 / -0.4 / 4.3 | -100.0 MW | +0.0 MW |
| **SA1** | 3.64 | **3.61** | -2.7 / 3.6 / 9.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 12.88 | **18.21** | 9.3 / 16.2 / 34.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 12.05 | **13.36** | 7.0 / 13.1 / 20.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4991` (`v3`: 825 · `v4`: 1516 · `v5`: 2650)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,022,434.71` vs AEMO Baseline `A$1,677,662.90` (**+344,771.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,986,023.52` vs AEMO Baseline `A$1,643,176.72` (**+342,846.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,637.35` vs AEMO Baseline `A$56,080.34` (**-6,442.98**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,035,769.46` (`552.1 MWh`) vs AEMO Baseline `A$1,699,237.31` (`344.9 MWh`) (**+336,532.15**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.54 | 9.43 | -24.8% |
| QLD1 | 10.61 | 7.94 | -25.2% |
| SA1 | 28.36 | 23.52 | -17.1% |
| TAS1 | 19.22 | 13.26 | -31.0% |
| VIC1 | 22.93 | 16.49 | -28.1% |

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
