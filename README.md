# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T01:10:00+11:00`
- **Published (Sydney):** `2026-12-31T01:02:16.154388+11:00` (**`+164s`** before interval start)
- **SHA-256 Digest:** `02e916596573e9684e187f5831f7f32d1a8c95af752950ff437fb4d2c14f2250`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-0110.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.71 | **121.94** | 112.4 / 121.9 / 131.6 | +0.0 MW | +100.0 MW |
| **QLD1** | 116.85 | **118.30** | 109.9 / 117.8 / 128.1 | +0.0 MW | +0.0 MW |
| **SA1** | 127.50 | **125.32** | 111.4 / 124.9 / 140.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 122.27 | **114.14** | 101.2 / 114.9 / 124.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 130.30 | **123.14** | 111.1 / 123.1 / 135.3 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5936` (`v3`: 825 · `v4`: 1516 · `v5`: 3595)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,382,264.51` vs AEMO Baseline `A$1,967,902.02` (**+414,362.49**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,337,951.81` vs AEMO Baseline `A$1,926,572.60` (**+411,379.21**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$59,567.20` vs AEMO Baseline `A$68,311.28` (**-8,744.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,134.57` (`501.7 MWh`) vs AEMO Baseline `A$2,005,147.53` (`594.3 MWh`) (**+392,987.04**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.11 | 9.31 | -23.1% |
| QLD1 | 11.05 | 8.21 | -25.7% |
| SA1 | 26.97 | 21.81 | -19.1% |
| TAS1 | 19.91 | 13.67 | -31.4% |
| VIC1 | 23.29 | 16.73 | -28.2% |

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
