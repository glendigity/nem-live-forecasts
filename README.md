# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T03:00:00+11:00`
- **Published (Sydney):** `2027-01-01T02:53:22.582840+11:00` (**`+98s`** before interval start)
- **SHA-256 Digest:** `f785cf8f6d0820b5f42e182d822f644b6053b65ac7c4a28a67a26a1268909b15`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-0300.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.65 | **87.71** | 78.1 / 87.2 / 99.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 79.96 | **92.10** | 82.0 / 91.3 / 104.7 | +100.0 MW | +0.0 MW |
| **SA1** | 92.44 | **92.68** | 82.6 / 92.6 / 103.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 90.46 | **91.44** | 82.2 / 91.3 / 101.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 89.04 | **90.34** | 80.9 / 90.1 / 100.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6225` (`v3`: 825 · `v4`: 1516 · `v5`: 3884)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,460,096.19` vs AEMO Baseline `A$2,043,489.53` (**+416,606.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,413,967.61` vs AEMO Baseline `A$2,000,262.66` (**+413,704.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,195.66` vs AEMO Baseline `A$71,053.62` (**-8,857.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,505,651.88` (`835.9 MWh`) vs AEMO Baseline `A$2,102,461.51` (`852.9 MWh`) (**+403,190.37**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.87 | 9.18 | -22.7% |
| QLD1 | 10.89 | 8.12 | -25.5% |
| SA1 | 26.50 | 21.55 | -18.7% |
| TAS1 | 19.46 | 13.53 | -30.5% |
| VIC1 | 22.62 | 16.26 | -28.1% |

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
