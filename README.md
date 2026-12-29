# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T08:35:00+11:00`
- **Published (Sydney):** `2026-12-30T08:27:14.398126+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `aac80cbe12c30cd5ee60f614faad07c2dae071513669cfadd267892d02f2a3b1`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0835.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 85.50 | **89.79** | 77.6 / 88.7 / 105.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 80.54 | **81.78** | 72.1 / 81.0 / 94.1 | +0.0 MW | +0.0 MW |
| **SA1** | -5.22 | **41.13** | -8.9 / 33.8 / 114.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 50.09 | **-10.51** | -32.8 / -12.5 / 20.9 | +0.0 MW | +100.0 MW |
| **VIC1** | -10.01 | **-9.77** | -15.3 / -9.7 / -4.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5747` (`v3`: 825 · `v4`: 1516 · `v5`: 3406)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,335,049.71` vs AEMO Baseline `A$1,944,821.01` (**+390,228.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,202.93` vs AEMO Baseline `A$1,904,628.39` (**+387,574.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,447.89` vs AEMO Baseline `A$65,038.85` (**-8,590.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,330,209.40` (`254.7 MWh`) vs AEMO Baseline `A$1,948,769.51` (`234.3 MWh`) (**+381,439.89**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.10 | 9.24 | -23.7% |
| QLD1 | 10.76 | 8.07 | -25.0% |
| SA1 | 27.36 | 22.12 | -19.2% |
| TAS1 | 20.01 | 13.77 | -31.2% |
| VIC1 | 23.79 | 17.09 | -28.1% |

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
