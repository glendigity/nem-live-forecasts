# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T23:10:00+11:00`
- **Published (Sydney):** `2026-12-30T23:02:18.450915+11:00` (**`+162s`** before interval start)
- **SHA-256 Digest:** `ec612b4b65b51f351d7b9138340bf30357b3617f1f8aeed72d362b8908979e22`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-2310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 114.54 | **115.06** | 105.4 / 114.5 / 126.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 128.13 | **146.19** | 129.3 / 144.7 / 167.4 | +0.0 MW | +0.0 MW |
| **SA1** | 98.01 | **101.83** | 91.2 / 101.4 / 113.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 92.17 | **93.42** | 85.4 / 93.4 / 101.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 95.00 | **96.75** | 88.1 / 96.5 / 106.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5918` (`v3`: 825 · `v4`: 1516 · `v5`: 3577)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,358,899.61` vs AEMO Baseline `A$1,957,892.52` (**+401,007.08**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,314,772.32` vs AEMO Baseline `A$1,916,641.85` (**+398,130.48**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$59,299.67` vs AEMO Baseline `A$67,963.02` (**-8,663.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,396,574.18` (`702.8 MWh`) vs AEMO Baseline `A$2,003,881.78` (`679.7 MWh`) (**+392,692.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.12 | 9.32 | -23.1% |
| QLD1 | 11.03 | 8.20 | -25.7% |
| SA1 | 27.00 | 21.84 | -19.1% |
| TAS1 | 19.93 | 13.68 | -31.4% |
| VIC1 | 23.32 | 16.75 | -28.2% |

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
