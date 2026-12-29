# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T11:15:00+11:00`
- **Published (Sydney):** `2026-12-29T11:07:12.223154+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `b263d8b0a8e5a214f6dc20a99b081a7db0b235c8977bb612c9a489b810a60144`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-1115.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 74.04 | **82.29** | 70.8 / 81.3 / 97.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 68.57 | **75.16** | 65.7 / 74.1 / 88.4 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-9.10** | -16.0 / -8.8 / -3.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 250.20 | **118.95** | 44.1 / 112.6 / 221.8 | +100.0 MW | +100.0 MW |
| **VIC1** | 245.41 | **150.17** | 32.8 / 142.2 / 301.6 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5515` (`v3`: 825 · `v4`: 1516 · `v5`: 3174)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,197,681.29` vs AEMO Baseline `A$1,824,805.09` (**+372,876.19**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,157,342.78` vs AEMO Baseline `A$1,787,004.71` (**+370,338.08**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,587.19` vs AEMO Baseline `A$60,005.37` (**-7,418.18**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,199,621.54` (`379.0 MWh`) vs AEMO Baseline `A$1,835,431.02` (`238.7 MWh`) (**+364,190.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.21 | 9.28 | -24.0% |
| QLD1 | 10.42 | 7.88 | -24.4% |
| SA1 | 27.96 | 22.60 | -19.2% |
| TAS1 | 19.01 | 13.13 | -30.9% |
| VIC1 | 22.13 | 15.93 | -28.0% |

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
