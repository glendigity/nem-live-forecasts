# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T03:50:00+11:00`
- **Published (Sydney):** `2026-12-29T03:42:08.929494+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `c40d5047099346d95eb64280e158c7c8c277dd31f4ca651be8385970a3995f1e`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-0350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 118.02 | **112.98** | 104.6 / 113.0 / 121.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 109.76 | **114.06** | 105.6 / 113.6 / 123.9 | +0.0 MW | +0.0 MW |
| **SA1** | 62.28 | **64.24** | 48.1 / 64.4 / 80.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 33.29 | **48.35** | 34.2 / 46.5 / 67.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.50 | **14.44** | 7.5 / 14.2 / 22.0 | +0.0 MW | +85.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5428` (`v3`: 825 · `v4`: 1516 · `v5`: 3087)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,190,778.54` vs AEMO Baseline `A$1,814,250.54` (**+376,528.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,150,935.12` vs AEMO Baseline `A$1,776,870.63` (**+374,064.49**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,117.97` vs AEMO Baseline `A$59,429.61` (**-7,311.65**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,165,089.30` (`20.3 MWh`) vs AEMO Baseline `A$1,803,936.00` (`72.6 MWh`) (**+361,153.31**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.30 | 9.34 | -24.1% |
| QLD1 | 10.50 | 7.93 | -24.5% |
| SA1 | 27.93 | 22.52 | -19.4% |
| TAS1 | 18.57 | 12.95 | -30.3% |
| VIC1 | 22.17 | 15.97 | -27.9% |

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
