# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T23:40:00+11:00`
- **Published (Sydney):** `2026-12-28T23:32:08.069212+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `c4c5811a91fc39c41642bbb4d37882bc1f63c27d18c3f7b869578695bb944076`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-2340.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 135.61 | **128.24** | 118.5 / 128.4 / 137.8 | +0.0 MW | +100.0 MW |
| **QLD1** | 121.39 | **126.21** | 117.4 / 125.7 / 136.5 | +0.0 MW | +0.0 MW |
| **SA1** | 129.00 | **129.97** | 115.1 / 129.7 / 145.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 110.22 | **110.02** | 101.9 / 109.8 / 118.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 129.00 | **128.21** | 116.3 / 127.9 / 141.1 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5380` (`v3`: 825 · `v4`: 1516 · `v5`: 3039)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,157,083.55` vs AEMO Baseline `A$1,765,780.59` (**+391,302.95**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,117,706.83` vs AEMO Baseline `A$1,728,840.95` (**+388,865.89**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,034.08` vs AEMO Baseline `A$59,239.80` (**-7,205.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,145,311.67` (`292.4 MWh`) vs AEMO Baseline `A$1,782,272.94` (`449.7 MWh`) (**+363,038.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.34 | 9.36 | -24.1% |
| QLD1 | 10.53 | 7.95 | -24.5% |
| SA1 | 28.05 | 22.61 | -19.4% |
| TAS1 | 18.57 | 12.95 | -30.3% |
| VIC1 | 22.05 | 15.89 | -28.0% |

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
