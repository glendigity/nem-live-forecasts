# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T16:10:00+11:00`
- **Published (Sydney):** `2026-12-18T16:02:09.597693+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `54237c51460b2a523d22ae414254355e5cbc34b02fa25a629a09f21256c4e857`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1610.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 70.50 | **114.80** | 79.9 / 113.2 / 153.2 | +0.0 MW | -100.0 MW |
| **QLD1** | 173.97 | **204.25** | 156.7 / 200.7 / 263.3 | +0.0 MW | +0.0 MW |
| **SA1** | -9.13 | **-11.18** | -18.8 / -10.4 / -6.5 | +0.0 MW | +0.0 MW |
| **TAS1** | -21.42 | **-30.05** | -57.2 / -27.9 / -9.1 | -100.0 MW | +0.0 MW |
| **VIC1** | -20.00 | **-31.46** | -52.5 / -29.4 / -16.4 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2548` (`v3`: 825 · `v4`: 1516 · `v5`: 207)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,187,226.69` vs AEMO Baseline `A$975,638.37` (**+211,588.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,168,608.92` vs AEMO Baseline `A$956,588.12` (**+212,020.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,884.44` vs AEMO Baseline `A$35,712.60` (**-4,828.16**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,181,522.29` (`428.0 MWh`) vs AEMO Baseline `A$969,757.90` (`554.3 MWh`) (**+211,764.39**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.35 | 11.41 | -30.2% |
| QLD1 | 14.41 | 10.56 | -26.7% |
| SA1 | 42.02 | 35.40 | -15.8% |
| TAS1 | 15.56 | 12.10 | -22.2% |
| VIC1 | 15.60 | 12.62 | -19.1% |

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
