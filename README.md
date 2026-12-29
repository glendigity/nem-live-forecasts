# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T00:15:00+11:00`
- **Published (Sydney):** `2026-12-30T00:07:09.008910+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `80f1f889e916a15b671911ac301cde23424a433088fa62cf710dd87945e0dc91`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **101.94** | 94.9 / 101.9 / 109.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **108.38** | 100.7 / 107.9 / 117.6 | +0.0 MW | +0.0 MW |
| **SA1** | 53.77 | **35.16** | 15.8 / 36.0 / 52.6 | +0.0 MW | +100.0 MW |
| **TAS1** | 73.14 | **71.15** | 64.8 / 71.4 / 76.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **-0.27** | -4.0 / -0.4 / 4.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5656` (`v3`: 825 · `v4`: 1516 · `v5`: 3315)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,334,673.53` vs AEMO Baseline `A$1,940,111.70` (**+394,561.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,084.07` vs AEMO Baseline `A$1,900,161.29` (**+391,922.78**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,011.23` vs AEMO Baseline `A$63,959.39` (**-7,948.16**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,333,507.57` (`327.2 MWh`) vs AEMO Baseline `A$1,950,611.52` (`323.0 MWh`) (**+382,896.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.22 | 9.31 | -23.8% |
| QLD1 | 10.83 | 8.12 | -25.0% |
| SA1 | 27.63 | 22.32 | -19.2% |
| TAS1 | 19.61 | 13.59 | -30.7% |
| VIC1 | 24.14 | 17.34 | -28.2% |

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
