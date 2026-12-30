# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T14:20:00+11:00`
- **Published (Sydney):** `2026-12-30T14:13:04.404883+11:00` (**`+116s`** before interval start)
- **SHA-256 Digest:** `aa5c3cff01c63233136ee1af553744d01719f9cd9d31d5aab8fa925976a97577`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1420.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 85.51 | **88.76** | 78.3 / 88.4 / 100.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 82.63 | **85.00** | 74.3 / 84.5 / 97.5 | -100.0 MW | +0.0 MW |
| **SA1** | -15.45 | **-14.97** | -21.3 / -15.0 / -8.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 50.09 | **-14.78** | -41.2 / -16.6 / 21.5 | +0.0 MW | +100.0 MW |
| **VIC1** | -20.00 | **-18.41** | -29.2 / -18.6 / -6.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5815` (`v3`: 825 · `v4`: 1516 · `v5`: 3474)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,331,621.70` vs AEMO Baseline `A$1,942,850.96` (**+388,770.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,288,606.97` vs AEMO Baseline `A$1,902,585.84` (**+386,021.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$57,741.39` vs AEMO Baseline `A$66,346.13` (**-8,604.75**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,339,202.01` (`312.5 MWh`) vs AEMO Baseline `A$1,956,601.40` (`256.0 MWh`) (**+382,600.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.03 | 9.25 | -23.2% |
| QLD1 | 10.73 | 8.04 | -25.0% |
| SA1 | 27.35 | 22.11 | -19.2% |
| TAS1 | 20.00 | 13.68 | -31.6% |
| VIC1 | 23.58 | 16.94 | -28.1% |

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
