# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T04:50:00+11:00`
- **Published (Sydney):** `2027-01-01T04:42:44.439520+11:00` (**`+136s`** before interval start)
- **SHA-256 Digest:** `7f453f597cdcbb11854443e2830c54c99566c83699b085c403e27440e35a1cb2`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-0450.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 100.20 | **89.58** | 79.2 / 89.8 / 99.3 | +100.0 MW | +0.0 MW |
| **QLD1** | 89.88 | **87.01** | 78.4 / 86.9 / 95.7 | +100.0 MW | +100.0 MW |
| **SA1** | 98.00 | **89.67** | 78.3 / 89.8 / 100.4 | +100.0 MW | +0.0 MW |
| **TAS1** | 102.11 | **93.56** | 82.5 / 94.1 / 102.8 | +0.0 MW | +100.0 MW |
| **VIC1** | 99.52 | **90.46** | 80.2 / 90.7 / 100.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6248` (`v3`: 825 · `v4`: 1516 · `v5`: 3907)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,470,588.97` vs AEMO Baseline `A$2,043,489.53` (**+427,099.45**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,424,335.40` vs AEMO Baseline `A$2,000,262.66` (**+424,072.74**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,598.09` vs AEMO Baseline `A$71,539.63` (**-8,941.55**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,506,132.93` (`700.4 MWh`) vs AEMO Baseline `A$2,105,372.14` (`852.9 MWh`) (**+400,760.79**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.85 | 9.16 | -22.7% |
| QLD1 | 10.88 | 8.10 | -25.6% |
| SA1 | 26.44 | 21.49 | -18.7% |
| TAS1 | 19.43 | 13.51 | -30.5% |
| VIC1 | 22.57 | 16.22 | -28.1% |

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
