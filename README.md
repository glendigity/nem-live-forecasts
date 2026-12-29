# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T04:10:00+11:00`
- **Published (Sydney):** `2026-12-30T04:03:20.321917+11:00` (**`+100s`** before interval start)
- **SHA-256 Digest:** `2f03d0fbce57c5f9a43ccb8e29f79bb405b8c1bbe3f264e1678a7efbb2c43a88`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0410.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 107.75 | **103.43** | 96.6 / 103.5 / 110.0 | +0.0 MW | +85.0 MW |
| **QLD1** | 101.49 | **103.13** | 96.3 / 102.8 / 111.0 | +0.0 MW | +0.0 MW |
| **SA1** | 39.05 | **38.11** | 31.7 / 38.0 / 44.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.11 | **36.63** | 5.3 / 38.6 / 63.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **-0.07** | -3.7 / -0.2 / 4.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5696` (`v3`: 825 · `v4`: 1516 · `v5`: 3355)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,337,809.33` vs AEMO Baseline `A$1,944,496.71` (**+393,312.62**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,295,137.57` vs AEMO Baseline `A$1,904,430.37` (**+390,707.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,221.83` vs AEMO Baseline `A$64,592.34` (**-8,370.51**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,327,600.88` (`274.4 MWh`) vs AEMO Baseline `A$1,946,817.60` (`284.8 MWh`) (**+380,783.28**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.17 | 9.28 | -23.7% |
| QLD1 | 10.81 | 8.11 | -25.0% |
| SA1 | 27.50 | 22.21 | -19.2% |
| TAS1 | 19.80 | 13.67 | -30.9% |
| VIC1 | 23.98 | 17.22 | -28.2% |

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
