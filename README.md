# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T18:30:00+11:00`
- **Published (Sydney):** `2026-12-30T18:22:56.554521+11:00` (**`+124s`** before interval start)
- **SHA-256 Digest:** `c9e58011a4da95c9753ed7d4f8c02a0eaf81918aac77722d043dd277fe33be8b`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1830.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -8.16 | **54.68** | 12.6 / 54.1 / 95.6 | +0.0 MW | -100.0 MW |
| **QLD1** | 239.88 | **222.94** | 168.6 / 223.1 / 277.8 | +100.0 MW | +100.0 MW |
| **SA1** | -7.40 | **-7.42** | -12.8 / -7.3 / -2.8 | +0.0 MW | -100.0 MW |
| **TAS1** | -4.58 | **4.84** | -10.6 / 0.2 / 36.3 | +0.0 MW | -100.0 MW |
| **VIC1** | -8.00 | **-2.67** | -13.4 / -4.0 / 12.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5860` (`v3`: 825 · `v4`: 1516 · `v5`: 3519)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,324,663.73` vs AEMO Baseline `A$1,936,490.94` (**+388,172.79**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,280,923.25` vs AEMO Baseline `A$1,895,596.41` (**+385,326.84**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,352.15` vs AEMO Baseline `A$66,959.10` (**-8,606.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,354,734.01` (`831.1 MWh`) vs AEMO Baseline `A$1,961,497.87` (`736.0 MWh`) (**+393,236.14**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.06 | 9.31 | -22.8% |
| QLD1 | 10.91 | 8.10 | -25.8% |
| SA1 | 27.16 | 21.97 | -19.1% |
| TAS1 | 20.01 | 13.71 | -31.5% |
| VIC1 | 23.46 | 16.84 | -28.2% |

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
