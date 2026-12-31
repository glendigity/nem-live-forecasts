# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T19:15:00+11:00`
- **Published (Sydney):** `2026-12-31T19:07:08.973665+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `9703981ebec90ce2bbe7a24d843c03693293e9c990b6f6f755eff269c14ca9eb`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1915.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 74.06 | **77.85** | 68.3 / 77.4 / 88.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 117.73 | **118.58** | 107.3 / 118.6 / 129.6 | +0.0 MW | +0.0 MW |
| **SA1** | -41.32 | **-10.98** | -37.4 / -15.6 / 28.0 | +0.0 MW | +0.0 MW |
| **TAS1** | -8.52 | **-2.66** | -11.3 / -4.6 / 12.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.00 | **-4.63** | -11.7 / -5.5 / 5.1 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6139` (`v3`: 825 · `v4`: 1516 · `v5`: 3798)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,452,586.76` vs AEMO Baseline `A$2,041,506.70` (**+411,080.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,406,594.72` vs AEMO Baseline `A$1,998,400.19` (**+408,194.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,673.64` vs AEMO Baseline `A$70,533.75` (**-8,860.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,483,680.24` (`910.7 MWh`) vs AEMO Baseline `A$2,083,282.63` (`909.1 MWh`) (**+400,397.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.98 | 9.26 | -22.7% |
| QLD1 | 10.97 | 8.18 | -25.4% |
| SA1 | 26.78 | 21.78 | -18.7% |
| TAS1 | 19.68 | 13.67 | -30.5% |
| VIC1 | 22.87 | 16.43 | -28.2% |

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
