# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T03:30:00+11:00`
- **Published (Sydney):** `2026-12-28T03:22:08.596464+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `a257f848a925d4dc25735311868b4808a6caf6a3883c2de3a73b582723ca193c`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-0330.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 121.44 | **111.86** | 101.5 / 112.3 / 121.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 100.73 | **100.86** | 93.1 / 100.8 / 108.8 | +0.0 MW | +0.0 MW |
| **SA1** | 139.90 | **137.13** | 116.5 / 136.8 / 159.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 120.96 | **111.58** | 97.2 / 112.4 / 123.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 131.33 | **123.38** | 108.3 / 123.6 / 137.8 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5148` (`v3`: 825 · `v4`: 1516 · `v5`: 2807)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,088,397.98` vs AEMO Baseline `A$1,719,445.10` (**+368,952.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,050,689.36` vs AEMO Baseline `A$1,683,723.59` (**+366,965.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,822.58` vs AEMO Baseline `A$57,381.44` (**-6,558.86**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,087,690.90` (`360.7 MWh`) vs AEMO Baseline `A$1,745,109.61` (`530.6 MWh`) (**+342,581.29**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.51 | 9.42 | -24.7% |
| QLD1 | 10.60 | 7.96 | -24.9% |
| SA1 | 27.82 | 23.08 | -17.0% |
| TAS1 | 18.94 | 13.16 | -30.5% |
| VIC1 | 22.53 | 16.26 | -27.8% |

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
