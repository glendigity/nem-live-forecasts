# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T21:55:00+11:00`
- **Published (Sydney):** `2026-12-22T21:47:07.274926+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `bb943efe8aa4fa88c294f34385b0f33e07f6356448d1240d240ecd23daaf897a`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-2155.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.93 | **110.30** | 99.5 / 110.5 / 120.7 | +100.0 MW | +0.0 MW |
| **QLD1** | 101.98 | **105.14** | 96.1 / 104.9 / 114.9 | +100.0 MW | +0.0 MW |
| **SA1** | -39.01 | **-20.62** | -44.7 / -27.2 / 25.0 | -100.0 MW | -100.0 MW |
| **TAS1** | 117.12 | **147.72** | 96.4 / 139.6 / 224.7 | +100.0 MW | +100.0 MW |
| **VIC1** | 130.93 | **227.90** | 138.8 / 228.8 / 308.1 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3721` (`v3`: 825 · `v4`: 1516 · `v5`: 1380)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,779,480.77` vs AEMO Baseline `A$1,478,604.11` (**+300,876.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,751,174.87` vs AEMO Baseline `A$1,450,523.30` (**+300,651.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,715.49` vs AEMO Baseline `A$48,716.02` (**-6,000.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,784,448.53` (`435.0 MWh`) vs AEMO Baseline `A$1,503,640.87` (`566.3 MWh`) (**+280,807.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.04 | 10.18 | -27.5% |
| QLD1 | 12.02 | 8.92 | -25.8% |
| SA1 | 35.51 | 29.20 | -17.8% |
| TAS1 | 17.99 | 14.03 | -22.0% |
| VIC1 | 27.59 | 19.51 | -29.3% |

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
