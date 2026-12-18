# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T07:50:00+11:00`
- **Published (Sydney):** `2026-12-19T07:42:26.134571+11:00` (**`+154s`** before interval start)
- **SHA-256 Digest:** `a49aac635cb2384cbd6c62699ef5309735a9605c6a3ef54079de84d04332044a`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0750.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.40 | **99.87** | 82.4 / 100.1 / 116.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 69.10 | **65.25** | 48.9 / 65.8 / 79.9 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-20.70** | -56.0 / -15.8 / -1.0 | +0.0 MW | +0.0 MW |
| **TAS1** | -52.84 | **-38.72** | -61.4 / -40.1 / -12.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -50.11 | **-37.76** | -65.5 / -37.8 / -10.7 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2729` (`v3`: 825 · `v4`: 1516 · `v5`: 388)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,243,272.50` vs AEMO Baseline `A$1,019,777.26` (**+223,495.24**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,223,512.04` vs AEMO Baseline `A$999,799.86` (**+223,712.18**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,612.65` vs AEMO Baseline `A$36,614.43` (**-5,001.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,247,408.57` (`88.1 MWh`) vs AEMO Baseline `A$1,028,410.20` (`84.3 MWh`) (**+218,998.37**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.14 | 11.19 | -30.7% |
| QLD1 | 14.09 | 10.30 | -26.9% |
| SA1 | 39.91 | 33.54 | -16.0% |
| TAS1 | 15.18 | 11.90 | -21.6% |
| VIC1 | 15.57 | 12.58 | -19.2% |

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
