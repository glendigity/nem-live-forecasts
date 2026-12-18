# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T21:55:00+11:00`
- **Published (Sydney):** `2026-12-18T21:47:09.843855+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `eab2cba270dd50928788d977852589683ac0f194db5590462c5ec58e46882f30`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-2155.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 109.79 | **108.22** | 99.9 / 108.0 / 117.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **110.46** | 102.1 / 109.8 / 120.6 | +0.0 MW | +0.0 MW |
| **SA1** | 73.04 | **72.21** | 63.3 / 72.3 / 80.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 67.33 | **66.24** | 57.4 / 66.7 / 73.6 | +100.0 MW | +0.0 MW |
| **VIC1** | 40.00 | **39.42** | 32.9 / 39.3 / 46.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2613` (`v3`: 825 · `v4`: 1516 · `v5`: 272)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,215,558.75` vs AEMO Baseline `A$973,320.26` (**+242,238.49**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,196,351.01` vs AEMO Baseline `A$953,969.75` (**+242,381.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,287.39` vs AEMO Baseline `A$36,199.80` (**-4,912.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,214,425.48` (`453.5 MWh`) vs AEMO Baseline `A$995,468.76` (`663.9 MWh`) (**+218,956.72**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.40 | 11.45 | -30.2% |
| QLD1 | 14.53 | 10.58 | -27.2% |
| SA1 | 41.10 | 34.62 | -15.8% |
| TAS1 | 15.49 | 12.08 | -22.0% |
| VIC1 | 15.47 | 12.54 | -19.0% |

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
