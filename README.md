# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T07:35:00+11:00`
- **Published (Sydney):** `2026-12-31T07:27:42.545257+11:00` (**`+138s`** before interval start)
- **SHA-256 Digest:** `09d625ec79545e59f5ac5f1379a7ca60abec14fdfa4ea842108a89dadcf442c4`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-0735.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.92 | **81.83** | 69.9 / 81.4 / 95.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.00 | **75.22** | 63.9 / 74.8 / 88.0 | +0.0 MW | +0.0 MW |
| **SA1** | 77.78 | **50.75** | 8.2 / 52.3 / 90.9 | +100.0 MW | +100.0 MW |
| **TAS1** | 78.76 | **65.52** | 39.2 / 68.0 / 84.2 | +100.0 MW | +100.0 MW |
| **VIC1** | 77.52 | **61.19** | 36.2 / 61.1 / 86.6 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6012` (`v3`: 825 · `v4`: 1516 · `v5`: 3671)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,407,259.09` vs AEMO Baseline `A$1,997,927.40` (**+409,331.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,362,654.72` vs AEMO Baseline `A$1,956,282.56` (**+406,372.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,756.73` vs AEMO Baseline `A$69,574.72` (**-8,817.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,401,348.43` (`235.5 MWh`) vs AEMO Baseline `A$2,006,823.41` (`268.9 MWh`) (**+394,525.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.05 | 9.25 | -23.3% |
| QLD1 | 10.97 | 8.15 | -25.8% |
| SA1 | 26.74 | 21.61 | -19.2% |
| TAS1 | 19.77 | 13.57 | -31.3% |
| VIC1 | 23.11 | 16.59 | -28.2% |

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
