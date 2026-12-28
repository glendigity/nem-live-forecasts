# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T15:05:00+11:00`
- **Published (Sydney):** `2026-12-28T14:57:21.746061+11:00` (**`+159s`** before interval start)
- **SHA-256 Digest:** `09288d4e6a8cb002de81de1767673471535373893dd288f10f43da252122daf4`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-1505.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.15 | **85.78** | 76.9 / 85.5 / 95.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 78.38 | **82.71** | 74.4 / 82.0 / 93.6 | -100.0 MW | +0.0 MW |
| **SA1** | -56.00 | **-37.77** | -71.5 / -39.6 / 1.3 | -100.0 MW | -100.0 MW |
| **TAS1** | 67.24 | **64.17** | 48.6 / 65.3 / 76.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 62.73 | **64.60** | 50.7 / 64.6 / 78.6 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5275` (`v3`: 825 · `v4`: 1516 · `v5`: 2934)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,120,971.61` vs AEMO Baseline `A$1,745,857.67` (**+375,113.94**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,082,442.12` vs AEMO Baseline `A$1,709,527.83` (**+372,914.30**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,364.53` vs AEMO Baseline `A$58,494.73` (**-7,130.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,122,594.45` (`390.1 MWh`) vs AEMO Baseline `A$1,762,699.59` (`472.8 MWh`) (**+359,894.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.40 | 9.38 | -24.4% |
| QLD1 | 10.51 | 7.89 | -24.9% |
| SA1 | 27.55 | 22.70 | -17.6% |
| TAS1 | 18.76 | 13.06 | -30.4% |
| VIC1 | 22.30 | 16.04 | -28.1% |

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
