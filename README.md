# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T10:55:00+11:00`
- **Published (Sydney):** `2026-12-20T10:47:43.906685+11:00` (**`+137s`** before interval start)
- **SHA-256 Digest:** `2501b6f3ebb0d1a4d6b00d590e66798a8ece35b98467995a20b09be6f62f9a6f`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1055.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 51.00 | **57.07** | 48.1 / 56.4 / 68.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 27.00 | **37.34** | 26.2 / 35.6 / 54.0 | +0.0 MW | +0.0 MW |
| **SA1** | -20.00 | **-22.47** | -32.9 / -21.7 / -14.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -13.42 | **-10.19** | -23.1 / -11.6 / 8.1 | +0.0 MW | -100.0 MW |
| **VIC1** | -12.60 | **-11.83** | -23.0 / -11.8 / -0.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3037` (`v3`: 825 · `v4`: 1516 · `v5`: 696)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,743.53` vs AEMO Baseline `A$1,074,956.50` (**+228,787.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,857.58` vs AEMO Baseline `A$1,052,941.44` (**+228,916.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,656.02` vs AEMO Baseline `A$38,816.14` (**-5,160.12**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,318,388.45` (`308.2 MWh`) vs AEMO Baseline `A$1,089,241.72` (`325.4 MWh`) (**+229,146.72**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.39 | 10.92 | -29.0% |
| QLD1 | 13.28 | 9.84 | -25.9% |
| SA1 | 36.59 | 30.88 | -15.6% |
| TAS1 | 14.58 | 11.58 | -20.6% |
| VIC1 | 15.12 | 12.26 | -18.9% |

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
