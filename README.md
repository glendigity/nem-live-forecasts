# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T03:50:00+11:00`
- **Published (Sydney):** `2026-12-22T03:42:08.128394+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `8da810713a87ba4a492941524495968fd1defed0f386f42157f4ff2c83a75e4e`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-0350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 109.42 | **99.19** | 86.8 / 100.0 / 109.3 | +0.0 MW | +100.0 MW |
| **QLD1** | 93.09 | **90.79** | 81.3 / 91.1 / 99.1 | +0.0 MW | +0.0 MW |
| **SA1** | 60.74 | **53.06** | 38.6 / 53.6 / 65.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 33.74 | **24.20** | 3.0 / 23.3 / 48.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **16.29** | 3.8 / 14.5 / 33.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3517` (`v3`: 825 · `v4`: 1516 · `v5`: 1176)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,500,118.87` vs AEMO Baseline `A$1,240,263.23` (**+259,855.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,474,663.87` vs AEMO Baseline `A$1,214,950.03` (**+259,713.85**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,749.62` vs AEMO Baseline `A$44,746.34` (**-5,996.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,513,119.54` (`296.5 MWh`) vs AEMO Baseline `A$1,265,418.62` (`359.1 MWh`) (**+247,700.92**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.47 | 10.42 | -28.0% |
| QLD1 | 12.44 | 9.20 | -26.1% |
| SA1 | 34.18 | 28.15 | -17.7% |
| TAS1 | 16.32 | 12.52 | -23.3% |
| VIC1 | 17.79 | 13.12 | -26.2% |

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
