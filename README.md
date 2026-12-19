# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T17:05:00+11:00`
- **Published (Sydney):** `2026-12-19T16:58:48.880177+11:00` (**`+72s`** before interval start)
- **SHA-256 Digest:** `77e27212bb0a743f5c20b861101ca924b96fa4120554d4352928b1055da86e71`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1705.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.02 | **84.52** | 71.1 / 84.3 / 98.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 73.95 | **79.71** | 69.5 / 79.2 / 91.3 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-10.58** | -19.1 / -9.6 / -5.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -33.64 | **-1.32** | -31.2 / -1.7 / 29.5 | +0.0 MW | -100.0 MW |
| **VIC1** | -34.89 | **-21.51** | -35.1 / -21.7 / -7.6 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2831` (`v3`: 825 · `v4`: 1516 · `v5`: 490)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,261,119.19` vs AEMO Baseline `A$1,036,481.68` (**+224,637.51**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,240,766.80` vs AEMO Baseline `A$1,015,812.96` (**+224,953.84**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,545.84` vs AEMO Baseline `A$37,454.08` (**-4,908.24**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,271,416.15` (`483.4 MWh`) vs AEMO Baseline `A$1,052,717.29` (`505.5 MWh`) (**+218,698.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.94 | 11.24 | -29.5% |
| QLD1 | 13.85 | 10.18 | -26.5% |
| SA1 | 38.83 | 32.76 | -15.6% |
| TAS1 | 14.98 | 11.91 | -20.5% |
| VIC1 | 15.33 | 12.56 | -18.1% |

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
