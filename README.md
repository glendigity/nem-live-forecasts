# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T10:20:00+11:00`
- **Published (Sydney):** `2026-12-28T10:12:13.537059+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `4df3d64f2b55f584e5f284a998de058ec3aa93acec72bf26f191a6b83b6c3a8e`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-1020.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 53.11 | **60.45** | 50.9 / 59.8 / 72.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 49.75 | **57.27** | 48.2 / 56.3 / 69.7 | +0.0 MW | +0.0 MW |
| **SA1** | -39.02 | **-7.38** | -31.1 / -7.8 / 16.8 | +100.0 MW | +0.0 MW |
| **TAS1** | 35.46 | **34.14** | 24.5 / 34.5 / 42.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 32.25 | **30.53** | 23.1 / 30.6 / 37.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5221` (`v3`: 825 · `v4`: 1516 · `v5`: 2880)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,124,252.65` vs AEMO Baseline `A$1,744,360.36` (**+379,892.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,085,998.17` vs AEMO Baseline `A$1,708,222.19` (**+377,775.98**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,117.26` vs AEMO Baseline `A$58,246.73` (**-7,129.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,125,068.42` (`170.0 MWh`) vs AEMO Baseline `A$1,760,191.43` (`363.0 MWh`) (**+364,876.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.47 | 9.40 | -24.7% |
| QLD1 | 10.55 | 7.93 | -24.9% |
| SA1 | 27.67 | 22.87 | -17.3% |
| TAS1 | 18.86 | 13.10 | -30.5% |
| VIC1 | 22.45 | 16.14 | -28.1% |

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
