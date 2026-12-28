# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T22:10:00+11:00`
- **Published (Sydney):** `2026-12-28T22:02:12.115177+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `56171fe7ec69b97d29d079b783490e570d59b1aae2e4474ebfdb4518cc0016e1`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-2210.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 141.00 | **144.26** | 126.4 / 143.3 / 165.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 139.50 | **160.81** | 139.5 / 158.2 / 189.5 | +100.0 MW | +0.0 MW |
| **SA1** | 176.52 | **163.91** | 137.5 / 164.2 / 189.5 | +0.0 MW | +100.0 MW |
| **TAS1** | 110.67 | **112.66** | 102.1 / 111.7 / 126.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 199.71 | **166.59** | 137.9 / 167.0 / 194.4 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5362` (`v3`: 825 · `v4`: 1516 · `v5`: 3021)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,148,708.22` vs AEMO Baseline `A$1,761,745.41` (**+386,962.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,109,420.67` vs AEMO Baseline `A$1,724,864.10` (**+384,556.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,998.61` vs AEMO Baseline `A$59,182.97` (**-7,184.36**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,143,526.91` (`355.7 MWh`) vs AEMO Baseline `A$1,781,639.94` (`479.6 MWh`) (**+361,886.97**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.35 | 9.38 | -24.1% |
| QLD1 | 10.55 | 7.95 | -24.6% |
| SA1 | 28.11 | 22.66 | -19.4% |
| TAS1 | 18.62 | 12.97 | -30.3% |
| VIC1 | 22.10 | 15.92 | -28.0% |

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
