# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T02:30:00+11:00`
- **Published (Sydney):** `2026-12-31T02:22:48.086340+11:00` (**`+132s`** before interval start)
- **SHA-256 Digest:** `7f44a4b60df96075ee2526beeaa531caa016fe1cd61d706ff0e4cb49fc8320d2`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-0230.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 115.19 | **112.00** | 104.4 / 111.8 / 120.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **107.53** | 100.6 / 107.2 / 115.5 | +0.0 MW | +0.0 MW |
| **SA1** | 107.69 | **112.37** | 101.1 / 111.6 / 126.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 100.74 | **99.97** | 92.9 / 100.1 / 106.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 107.36 | **107.28** | 98.8 / 106.9 / 116.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5954` (`v3`: 825 · `v4`: 1516 · `v5`: 3613)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,389,664.88` vs AEMO Baseline `A$1,968,864.08` (**+420,800.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,345,268.84` vs AEMO Baseline `A$1,927,509.65` (**+417,759.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$59,965.36` vs AEMO Baseline `A$68,735.53` (**-8,770.17**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,205.88` (`428.1 MWh`) vs AEMO Baseline `A$2,006,132.94` (`583.9 MWh`) (**+392,072.94**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.09 | 9.29 | -23.1% |
| QLD1 | 11.04 | 8.20 | -25.7% |
| SA1 | 26.92 | 21.77 | -19.1% |
| TAS1 | 19.88 | 13.64 | -31.4% |
| VIC1 | 23.25 | 16.70 | -28.2% |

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
