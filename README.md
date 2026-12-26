# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T09:50:00+11:00`
- **Published (Sydney):** `2026-12-27T09:42:15.248781+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `e8c1a9f8913b1b5e359982de8abcb7080ef730c43d7555c1e6eee9e55f1e223a`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-0950.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 8.00 | **11.63** | 6.6 / 11.2 / 18.2 | +0.0 MW | +0.0 MW |
| **QLD1** | -5.00 | **-5.52** | -9.1 / -5.6 / -1.7 | +0.0 MW | +0.0 MW |
| **SA1** | 7.53 | **9.97** | 3.6 / 9.6 / 17.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 8.79 | **11.19** | 6.1 / 10.6 / 18.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 8.25 | **11.26** | 5.8 / 10.8 / 18.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4947` (`v3`: 825 · `v4`: 1516 · `v5`: 2606)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,019,825.51` vs AEMO Baseline `A$1,676,071.99` (**+343,753.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,984,020.46` vs AEMO Baseline `A$1,641,810.81` (**+342,209.65**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,446.36` vs AEMO Baseline `A$55,843.16` (**-6,396.80**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,030,601.85` (`43.4 MWh`) vs AEMO Baseline `A$1,695,233.18` (`154.1 MWh`) (**+335,368.67**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.63 | 9.48 | -25.0% |
| QLD1 | 10.70 | 7.99 | -25.3% |
| SA1 | 28.57 | 23.70 | -17.1% |
| TAS1 | 19.35 | 13.31 | -31.2% |
| VIC1 | 23.12 | 16.61 | -28.1% |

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
