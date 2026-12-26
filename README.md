# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T17:00:00+11:00`
- **Published (Sydney):** `2026-12-26T16:53:42.037631+11:00` (**`+78s`** before interval start)
- **SHA-256 Digest:** `e3026fa87c164372af0e21d39f040ce9ca82d0935920cc2d5cffa69ee60715b8`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-1700.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -5.51 | **-2.56** | -8.2 / -3.4 / 6.2 | +0.0 MW | +0.0 MW |
| **QLD1** | -4.51 | **-2.77** | -7.8 / -3.5 / 4.8 | +0.0 MW | +0.0 MW |
| **SA1** | -6.68 | **-8.57** | -14.7 / -8.3 / -3.7 | -100.0 MW | +0.0 MW |
| **TAS1** | 73.10 | **-10.26** | -44.9 / -12.0 / 36.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.62 | **-6.41** | -11.2 / -6.4 / -1.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4752` (`v3`: 825 · `v4`: 1516 · `v5`: 2411)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,936,384.73` vs AEMO Baseline `A$1,615,136.32` (**+321,248.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,902,032.61` vs AEMO Baseline `A$1,582,089.75` (**+319,942.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,680.35` vs AEMO Baseline `A$54,863.16` (**-6,182.81**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,950,712.96` (`772.4 MWh`) vs AEMO Baseline `A$1,636,952.91` (`699.4 MWh`) (**+313,760.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.79 | 9.57 | -25.2% |
| QLD1 | 10.81 | 8.07 | -25.3% |
| SA1 | 29.33 | 24.36 | -17.0% |
| TAS1 | 19.70 | 13.54 | -31.3% |
| VIC1 | 23.71 | 17.01 | -28.3% |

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
