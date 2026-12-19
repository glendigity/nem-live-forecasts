# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T07:55:00+11:00`
- **Published (Sydney):** `2026-12-20T07:48:41.463631+11:00` (**`+79s`** before interval start)
- **SHA-256 Digest:** `f9c040bd25e9128a3bfa9ff3b3f28e2a0ed384d812cd1d3cb69467e9a8d9885d`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0755.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 25.26 | **35.60** | 23.0 / 34.5 / 51.3 | -100.0 MW | +0.0 MW |
| **QLD1** | 23.34 | **27.37** | 17.5 / 26.4 / 40.2 | -100.0 MW | -100.0 MW |
| **SA1** | -10.53 | **-17.87** | -32.8 / -16.3 / -8.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.01 | **0.22** | -10.1 / -0.1 / 11.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **-1.53** | -10.2 / -1.3 / 6.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3003` (`v3`: 825 · `v4`: 1516 · `v5`: 662)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,308,605.39` vs AEMO Baseline `A$1,075,479.32` (**+233,126.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,287,018.19` vs AEMO Baseline `A$1,053,689.26` (**+233,328.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,347.68` vs AEMO Baseline `A$38,484.65` (**-5,136.97**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,315,832.35` (`63.7 MWh`) vs AEMO Baseline `A$1,088,811.94` (`218.3 MWh`) (**+227,020.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.44 | 10.92 | -29.3% |
| QLD1 | 13.32 | 9.85 | -26.1% |
| SA1 | 36.97 | 31.19 | -15.7% |
| TAS1 | 14.65 | 11.64 | -20.6% |
| VIC1 | 15.15 | 12.32 | -18.7% |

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
