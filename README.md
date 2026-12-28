# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T02:55:00+11:00`
- **Published (Sydney):** `2026-12-29T02:47:08.251846+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `34c1fdef1b9a1dc75741c1f33d71b66be43af01516d3e884a4db546a866ff06e`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-0255.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 102.36 | **103.65** | 95.9 / 103.5 / 112.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 101.49 | **110.46** | 102.1 / 109.6 / 121.1 | +0.0 MW | +0.0 MW |
| **SA1** | 81.02 | **-3.23** | -29.8 / -5.2 / 32.9 | +0.0 MW | +100.0 MW |
| **TAS1** | 79.55 | **75.15** | 67.0 / 75.6 / 81.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 86.11 | **79.13** | 66.3 / 79.6 / 90.3 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5416` (`v3`: 825 · `v4`: 1516 · `v5`: 3075)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,188,505.58` vs AEMO Baseline `A$1,813,457.26` (**+375,048.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,148,724.89` vs AEMO Baseline `A$1,776,122.17` (**+372,602.72**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,089.87` vs AEMO Baseline `A$59,398.81` (**-7,308.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,164,554.22` (`54.9 MWh`) vs AEMO Baseline `A$1,801,825.29` (`87.7 MWh`) (**+362,728.94**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.31 | 9.34 | -24.1% |
| QLD1 | 10.51 | 7.93 | -24.5% |
| SA1 | 27.98 | 22.53 | -19.5% |
| TAS1 | 18.60 | 12.97 | -30.3% |
| VIC1 | 22.19 | 16.00 | -27.9% |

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
