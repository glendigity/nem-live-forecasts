# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T16:20:00+11:00`
- **Published (Sydney):** `2026-12-20T16:12:11.596638+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `e0f9b1a588e9e58b6e113ee8abdb14357c2ed877264655b4b8a7722284809012`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1620.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 61.03 | **59.08** | 51.2 / 59.2 / 66.7 | +0.0 MW | -100.0 MW |
| **QLD1** | 54.98 | **54.70** | 47.8 / 54.4 / 62.7 | +0.0 MW | +0.0 MW |
| **SA1** | 40.00 | **-6.22** | -34.3 / -8.2 / 30.4 | -100.0 MW | -100.0 MW |
| **TAS1** | -5.81 | **-7.20** | -20.4 / -8.9 / 12.0 | -100.0 MW | +0.0 MW |
| **VIC1** | -168.70 | **19.29** | -36.2 / 20.3 / 60.8 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3101` (`v3`: 825 · `v4`: 1516 · `v5`: 760)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,318,487.69` vs AEMO Baseline `A$1,087,989.35` (**+230,498.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,296,235.07` vs AEMO Baseline `A$1,065,625.50` (**+230,609.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,962.10` vs AEMO Baseline `A$39,118.40` (**-5,156.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,333,239.09` (`612.8 MWh`) vs AEMO Baseline `A$1,098,197.80` (`529.9 MWh`) (**+235,041.29**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.17 | 10.81 | -28.7% |
| QLD1 | 13.11 | 9.70 | -26.0% |
| SA1 | 35.93 | 30.37 | -15.5% |
| TAS1 | 15.24 | 11.85 | -22.2% |
| VIC1 | 16.13 | 12.57 | -22.1% |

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
