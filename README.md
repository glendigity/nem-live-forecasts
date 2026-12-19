# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T10:00:00+11:00`
- **Published (Sydney):** `2026-12-20T09:52:33.268162+11:00` (**`+147s`** before interval start)
- **SHA-256 Digest:** `74cc83ace376adfa610f1c90b4c3ecac8303e106a04d1021b866a69ea3c32246`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1000.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 53.11 | **55.38** | 48.3 / 55.2 / 63.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 42.31 | **42.73** | 37.3 / 42.5 / 48.7 | +0.0 MW | +0.0 MW |
| **SA1** | -9.13 | **-10.55** | -22.9 / -9.5 / -2.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -36.69 | **-16.44** | -38.3 / -16.8 / 7.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -34.55 | **-18.86** | -33.4 / -19.4 / -3.1 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3027` (`v3`: 825 · `v4`: 1516 · `v5`: 686)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,743.53` vs AEMO Baseline `A$1,074,334.63` (**+229,408.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,857.58` vs AEMO Baseline `A$1,052,352.90` (**+229,504.68**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,588.87` vs AEMO Baseline `A$38,748.97` (**-5,160.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,318,267.59` (`308.2 MWh`) vs AEMO Baseline `A$1,088,703.26` (`294.7 MWh`) (**+229,564.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.43 | 10.94 | -29.1% |
| QLD1 | 13.32 | 9.86 | -26.0% |
| SA1 | 36.70 | 30.98 | -15.6% |
| TAS1 | 14.59 | 11.59 | -20.6% |
| VIC1 | 15.13 | 12.28 | -18.9% |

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
