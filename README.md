# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T16:55:00+11:00`
- **Published (Sydney):** `2026-12-30T16:47:12.609425+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `8d7f5c3a63e464eb2a6db706ae63e40d063b4f718d11f1dc256960ec75d04718`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1655.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.16 | **102.97** | 81.0 / 102.3 / 127.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 110.13 | **178.86** | 132.2 / 175.7 / 233.6 | +0.0 MW | -100.0 MW |
| **SA1** | -15.46 | **-15.88** | -21.0 / -15.9 / -10.7 | -100.0 MW | -100.0 MW |
| **TAS1** | -16.24 | **-3.56** | -17.6 / -8.3 / 27.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-14.43** | -20.3 / -14.7 / -7.7 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5843` (`v3`: 825 · `v4`: 1516 · `v5`: 3502)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,317,321.08` vs AEMO Baseline `A$1,937,347.33` (**+379,973.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,273,911.74` vs AEMO Baseline `A$1,896,740.54` (**+377,171.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,162.00` vs AEMO Baseline `A$66,748.73` (**-8,586.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,347,350.98` (`642.9 MWh`) vs AEMO Baseline `A$1,961,369.67` (`537.6 MWh`) (**+385,981.32**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.03 | 9.27 | -22.9% |
| QLD1 | 10.78 | 8.06 | -25.2% |
| SA1 | 27.24 | 22.03 | -19.1% |
| TAS1 | 20.00 | 13.66 | -31.7% |
| VIC1 | 23.50 | 16.88 | -28.2% |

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
