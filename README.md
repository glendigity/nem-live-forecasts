# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T02:40:00+11:00`
- **Published (Sydney):** `2026-12-31T02:32:09.889319+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `67fbfbe9308524264d5d8afb1d582fabb484611541b1dafdbc788170cd9b480d`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-0240.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 124.34 | **116.67** | 108.0 / 116.8 / 125.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 107.82 | **108.33** | 101.1 / 108.1 / 116.2 | +0.0 MW | +0.0 MW |
| **SA1** | 119.29 | **118.60** | 107.3 / 118.3 / 131.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 112.23 | **107.12** | 97.0 / 107.7 / 115.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 119.23 | **114.83** | 105.2 / 114.7 / 124.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5960` (`v3`: 825 · `v4`: 1516 · `v5`: 3619)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,390,478.81` vs AEMO Baseline `A$1,968,864.08` (**+421,614.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,346,074.44` vs AEMO Baseline `A$1,927,509.65` (**+418,564.79**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,030.26` vs AEMO Baseline `A$68,820.41` (**-8,790.15**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,087.13` (`419.0 MWh`) vs AEMO Baseline `A$2,006,544.58` (`583.9 MWh`) (**+391,542.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.08 | 9.29 | -23.1% |
| QLD1 | 11.03 | 8.19 | -25.7% |
| SA1 | 26.90 | 21.75 | -19.1% |
| TAS1 | 19.87 | 13.63 | -31.4% |
| VIC1 | 23.24 | 16.69 | -28.2% |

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
