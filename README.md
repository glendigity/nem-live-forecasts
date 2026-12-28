# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T17:20:00+11:00`
- **Published (Sydney):** `2026-12-28T17:12:12.726629+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `aaf086f59e8bde789bf1624f3159390e424b3c228c6cefe99d60bf3bedf20ce0`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-1720.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.40 | **109.62** | 97.6 / 109.2 / 123.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.15 | **107.86** | 93.8 / 105.9 / 128.6 | +0.0 MW | +0.0 MW |
| **SA1** | 120.44 | **126.41** | 98.6 / 126.6 / 153.4 | +0.0 MW | +100.0 MW |
| **TAS1** | 95.47 | **98.83** | 85.1 / 98.8 / 112.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 103.13 | **112.16** | 96.1 / 110.9 / 132.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5305` (`v3`: 825 · `v4`: 1516 · `v5`: 2964)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,103,323.77` vs AEMO Baseline `A$1,735,796.22` (**+367,527.55**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,064,446.25` vs AEMO Baseline `A$1,699,189.91` (**+365,256.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,714.06` vs AEMO Baseline `A$58,844.25` (**-7,130.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,133,078.67` (`694.2 MWh`) vs AEMO Baseline `A$1,771,792.53` (`660.8 MWh`) (**+361,286.15**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.38 | 9.38 | -24.2% |
| QLD1 | 10.47 | 7.87 | -24.8% |
| SA1 | 28.16 | 22.76 | -19.2% |
| TAS1 | 18.71 | 13.01 | -30.4% |
| VIC1 | 22.23 | 15.98 | -28.1% |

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
