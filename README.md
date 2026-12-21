# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T10:15:00+11:00`
- **Published (Sydney):** `2026-12-22T10:07:16.964760+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `554146bc6a74b3dd13500377200a7f6504ad735faacff8fd52c100ef27bbaa42`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 55.17 | **65.61** | 54.4 / 64.2 / 81.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 70.75 | **73.03** | 64.1 / 72.8 / 82.8 | +0.0 MW | +0.0 MW |
| **SA1** | -5.00 | **-6.37** | -24.7 / -7.8 / 17.2 | +0.0 MW | -100.0 MW |
| **TAS1** | 186.03 | **53.76** | -3.0 / 50.0 / 132.0 | +100.0 MW | +100.0 MW |
| **VIC1** | 178.48 | **61.99** | 21.9 / 55.2 / 128.6 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3590` (`v3`: 825 · `v4`: 1516 · `v5`: 1249)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,511,612.58` vs AEMO Baseline `A$1,264,336.36` (**+247,276.21**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,485,478.00` vs AEMO Baseline `A$1,238,324.83` (**+247,153.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,157.82` vs AEMO Baseline `A$45,116.49` (**-5,958.67**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,526,812.30` (`512.5 MWh`) vs AEMO Baseline `A$1,275,303.62` (`320.7 MWh`) (**+251,508.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.34 | 10.30 | -28.2% |
| QLD1 | 12.27 | 9.09 | -25.9% |
| SA1 | 33.65 | 27.72 | -17.6% |
| TAS1 | 16.41 | 12.62 | -23.1% |
| VIC1 | 18.09 | 13.21 | -27.0% |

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
