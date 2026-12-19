# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T07:15:00+11:00`
- **Published (Sydney):** `2026-12-20T07:07:18.523529+11:00` (**`+162s`** before interval start)
- **SHA-256 Digest:** `6d68bb2aa7cfc83c779a64842e59ff5976fe0a2c9d0c4d4a4d1667af42fda8d0`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0715.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 58.11 | **54.59** | 44.7 / 54.7 / 64.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 53.36 | **53.96** | 44.4 / 54.0 / 63.2 | +0.0 MW | +0.0 MW |
| **SA1** | 34.03 | **24.91** | 4.8 / 26.5 / 39.7 | +100.0 MW | +100.0 MW |
| **TAS1** | 26.84 | **25.12** | 13.8 / 24.9 / 36.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 24.19 | **20.74** | 12.5 / 21.0 / 27.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2998` (`v3`: 825 · `v4`: 1516 · `v5`: 657)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,308,801.71` vs AEMO Baseline `A$1,073,961.81` (**+234,839.89**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,287,248.90` vs AEMO Baseline `A$1,052,238.42` (**+235,010.48**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,328.46` vs AEMO Baseline `A$38,459.20` (**-5,130.74**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,298,232.17` (`50.9 MWh`) vs AEMO Baseline `A$1,078,561.93` (`257.2 MWh`) (**+219,670.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.45 | 10.92 | -29.3% |
| QLD1 | 13.33 | 9.85 | -26.1% |
| SA1 | 37.02 | 31.22 | -15.7% |
| TAS1 | 14.64 | 11.64 | -20.5% |
| VIC1 | 15.15 | 12.33 | -18.6% |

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
