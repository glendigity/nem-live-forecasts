# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T02:40:00+11:00`
- **Published (Sydney):** `2026-12-18T02:32:12.143759+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `4c7976c4dda8f98196ae089b2e45d110cf221b7fc9fb799f10a10a3b2c395a3e`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0240.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 140.38 | **128.80** | 116.9 / 129.5 / 138.6 | +85.0 MW | +100.0 MW |
| **QLD1** | 131.39 | **130.35** | 120.8 / 130.4 / 139.6 | +0.0 MW | +0.0 MW |
| **SA1** | 96.30 | **93.02** | 80.2 / 93.9 / 102.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 63.74 | **61.02** | 53.1 / 61.6 / 66.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **14.40** | 10.4 / 14.2 / 18.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2393` (`v3`: 825 · `v4`: 1516 · `v5`: 52)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,172,730.67` vs AEMO Baseline `A$942,922.09` (**+229,808.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,155,084.38` vs AEMO Baseline `A$924,960.18` (**+230,124.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,506.47` vs AEMO Baseline `A$34,305.06` (**-4,798.59**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,157,507.62` (`227.6 MWh`) vs AEMO Baseline `A$949,652.25` (`413.8 MWh`) (**+207,855.37**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.74 | 11.45 | -31.6% |
| QLD1 | 14.64 | 10.72 | -26.8% |
| SA1 | 44.02 | 37.04 | -15.8% |
| TAS1 | 15.73 | 12.13 | -22.9% |
| VIC1 | 15.97 | 12.83 | -19.7% |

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
