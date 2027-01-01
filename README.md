# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T20:15:00+11:00`
- **Published (Sydney):** `2027-01-01T20:07:12.616092+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `852596fc170a48ea819652518799d3f32711815a9e64623ee8969d5437c11f79`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-2015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 90.25 | **85.53** | 78.7 / 85.8 / 91.5 | +0.0 MW | +100.0 MW |
| **QLD1** | 88.55 | **93.08** | 85.9 / 92.7 / 101.4 | +100.0 MW | +0.0 MW |
| **SA1** | 79.39 | **79.75** | 71.2 / 79.6 / 88.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 78.56 | **78.84** | 72.4 / 78.9 / 85.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 81.68 | **79.59** | 72.4 / 79.8 / 86.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6402` (`v3`: 825 · `v4`: 1516 · `v5`: 4061)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,549,330.22` vs AEMO Baseline `A$2,099,046.95` (**+450,283.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,501,393.74` vs AEMO Baseline `A$2,054,478.42` (**+446,915.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,698.82` vs AEMO Baseline `A$72,507.16` (**-8,808.34**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,600,550.39` (`931.3 MWh`) vs AEMO Baseline `A$2,154,541.02` (`835.7 MWh`) (**+446,009.37**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.73 | 9.08 | -22.6% |
| QLD1 | 10.75 | 8.01 | -25.5% |
| SA1 | 26.54 | 21.47 | -19.1% |
| TAS1 | 19.30 | 13.49 | -30.1% |
| VIC1 | 22.47 | 16.02 | -28.7% |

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
