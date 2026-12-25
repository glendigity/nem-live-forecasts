# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T23:05:00+11:00`
- **Published (Sydney):** `2026-12-25T22:57:11.191123+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `9f6b4b15c783b8c55d61a491ee0ee357a9252358d6a72201649aeec926a9edd4`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-2305.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 78.42 | **75.70** | 69.7 / 75.7 / 81.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 78.08 | **79.39** | 73.1 / 79.1 / 86.4 | +0.0 MW | +0.0 MW |
| **SA1** | 25.00 | **25.13** | 18.4 / 24.8 / 32.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.08 | **-8.30** | -28.0 / -9.5 / 17.8 | -88.2 MW | +100.0 MW |
| **VIC1** | -6.10 | **-3.46** | -8.4 / -3.9 / 2.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4563` (`v3`: 825 · `v4`: 1516 · `v5`: 2222)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,906,391.69` vs AEMO Baseline `A$1,598,187.32` (**+308,204.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,873,204.60` vs AEMO Baseline `A$1,566,003.50` (**+307,201.09**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,932.82` vs AEMO Baseline `A$54,059.21` (**-6,126.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,935,729.86` (`896.0 MWh`) vs AEMO Baseline `A$1,627,809.19` (`790.3 MWh`) (**+307,920.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.11 | 9.80 | -25.2% |
| QLD1 | 11.11 | 8.29 | -25.4% |
| SA1 | 30.39 | 25.23 | -17.0% |
| TAS1 | 19.30 | 13.68 | -29.1% |
| VIC1 | 24.57 | 17.59 | -28.4% |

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
