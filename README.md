# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T10:00:00+11:00`
- **Published (Sydney):** `2026-12-30T09:52:09.836784+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `64eca85ca0b9dc8073a024c61ec952c2d6f2ac0fd8fcff4740a09b0d33d30e09`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1000.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.02 | **88.84** | 77.4 / 87.8 / 104.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 68.51 | **74.38** | 65.6 / 73.1 / 87.6 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **-7.19** | -13.6 / -7.2 / -0.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 50.11 | **2.67** | -21.1 / 1.0 / 34.4 | +0.0 MW | +100.0 MW |
| **VIC1** | -15.03 | **-6.97** | -14.8 / -7.9 / 3.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5765` (`v3`: 825 · `v4`: 1516 · `v5`: 3424)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,336,827.25` vs AEMO Baseline `A$1,944,567.01` (**+392,260.23**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,293,938.57` vs AEMO Baseline `A$1,904,343.56` (**+389,595.01**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,560.35` vs AEMO Baseline `A$65,174.06` (**-8,613.71**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,338,922.38` (`262.4 MWh`) vs AEMO Baseline `A$1,956,086.40` (`234.3 MWh`) (**+382,835.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.08 | 9.24 | -23.5% |
| QLD1 | 10.75 | 8.06 | -25.0% |
| SA1 | 27.57 | 22.29 | -19.2% |
| TAS1 | 20.06 | 13.77 | -31.4% |
| VIC1 | 23.73 | 17.05 | -28.2% |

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
