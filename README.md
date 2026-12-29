# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T08:10:00+11:00`
- **Published (Sydney):** `2026-12-30T08:02:19.380753+11:00` (**`+161s`** before interval start)
- **SHA-256 Digest:** `a59a3a71d7ce19949b8c7ef50c85c3f038640add77fad2999799f1d9215a6a7a`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0810.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 85.50 | **91.00** | 79.4 / 90.1 / 105.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 79.01 | **84.18** | 74.3 / 83.2 / 97.5 | +0.0 MW | +0.0 MW |
| **SA1** | -4.22 | **44.06** | -9.3 / 36.2 / 122.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 49.41 | **-9.05** | -32.8 / -11.4 / 24.1 | +0.0 MW | +100.0 MW |
| **VIC1** | -12.11 | **-14.23** | -20.3 / -13.9 / -9.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5741` (`v3`: 825 · `v4`: 1516 · `v5`: 3400)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,336,221.73` vs AEMO Baseline `A$1,944,004.25` (**+392,217.48**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,293,407.02` vs AEMO Baseline `A$1,903,829.35` (**+389,577.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,420.12` vs AEMO Baseline `A$64,989.76` (**-8,569.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,337,165.50` (`239.3 MWh`) vs AEMO Baseline `A$1,956,184.40` (`253.6 MWh`) (**+380,981.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.11 | 9.24 | -23.7% |
| QLD1 | 10.77 | 8.07 | -25.0% |
| SA1 | 27.33 | 22.08 | -19.2% |
| TAS1 | 20.01 | 13.78 | -31.1% |
| VIC1 | 23.81 | 17.11 | -28.2% |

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
