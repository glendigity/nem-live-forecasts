# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T00:45:00+11:00`
- **Published (Sydney):** `2026-12-20T00:37:15.756735+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `4fddc14ee68332f16e69c2f27f2eba3266105bedae1858ce98889c387e52007f`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0045.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 101.23 | **91.27** | 83.1 / 91.8 / 98.0 | +0.0 MW | +100.0 MW |
| **QLD1** | 85.58 | **85.16** | 79.1 / 85.1 / 91.2 | +0.0 MW | +0.0 MW |
| **SA1** | 83.53 | **76.48** | 65.0 / 77.3 / 84.8 | +0.0 MW | +100.0 MW |
| **TAS1** | 73.57 | **69.83** | 62.2 / 70.4 / 75.4 | +100.0 MW | +100.0 MW |
| **VIC1** | 56.01 | **48.12** | 32.8 / 48.7 / 61.7 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2925` (`v3`: 825 · `v4`: 1516 · `v5`: 584)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,280,905.73` vs AEMO Baseline `A$1,040,241.43` (**+240,664.30**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,259,903.34` vs AEMO Baseline `A$1,019,059.70` (**+240,843.64**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,026.44` vs AEMO Baseline `A$38,020.59` (**-4,994.15**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,294,742.39` (`530.8 MWh`) vs AEMO Baseline `A$1,081,587.37` (`811.3 MWh`) (**+213,155.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.69 | 11.10 | -29.3% |
| QLD1 | 13.58 | 10.03 | -26.1% |
| SA1 | 37.78 | 31.84 | -15.7% |
| TAS1 | 14.82 | 11.78 | -20.5% |
| VIC1 | 15.19 | 12.42 | -18.3% |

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
