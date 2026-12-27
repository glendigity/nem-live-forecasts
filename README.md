# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T21:05:00+11:00`
- **Published (Sydney):** `2026-12-27T20:57:47.661037+11:00` (**`+133s`** before interval start)
- **SHA-256 Digest:** `bf25874ff0d644fa70dce049a840c3b4d7726f875a8820ea6f86e7070dc53caa`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-2105.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.89 | **114.77** | 100.6 / 115.5 / 127.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 129.06 | **120.60** | 106.6 / 120.7 / 134.2 | +0.0 MW | +100.0 MW |
| **SA1** | 120.20 | **111.34** | 97.3 / 111.3 / 125.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 112.48 | **100.83** | 87.0 / 101.6 / 112.1 | +100.0 MW | +0.0 MW |
| **VIC1** | 119.33 | **109.31** | 96.9 / 109.5 / 121.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5070` (`v3`: 825 · `v4`: 1516 · `v5`: 2729)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,039,017.33` vs AEMO Baseline `A$1,688,563.82` (**+350,453.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,001,766.85` vs AEMO Baseline `A$1,653,108.98` (**+348,657.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,551.74` vs AEMO Baseline `A$57,076.68` (**-6,524.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,090,036.71` (`840.9 MWh`) vs AEMO Baseline `A$1,745,119.33` (`819.9 MWh`) (**+344,917.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.56 | 9.47 | -24.6% |
| QLD1 | 10.66 | 8.00 | -25.0% |
| SA1 | 28.07 | 23.30 | -17.0% |
| TAS1 | 19.11 | 13.27 | -30.6% |
| VIC1 | 22.72 | 16.39 | -27.9% |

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
