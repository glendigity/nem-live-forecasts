# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T04:35:00+11:00`
- **Published (Sydney):** `2026-12-30T04:27:12.642654+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `8faa84cabc8d94f0f4f453c26223e8356306f631e6f89527ec8db79eba614437`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0435.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.00 | **114.36** | 105.8 / 114.4 / 122.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 111.60 | **113.00** | 104.9 / 112.6 / 122.2 | +0.0 MW | -100.0 MW |
| **SA1** | 43.80 | **42.97** | 36.2 / 42.9 / 50.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.11 | **40.67** | 9.1 / 42.4 / 68.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.00 | **0.07** | -3.7 / -0.2 / 4.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5702` (`v3`: 825 · `v4`: 1516 · `v5`: 3361)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,337,809.33` vs AEMO Baseline `A$1,944,496.61` (**+393,312.72**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,295,137.57` vs AEMO Baseline `A$1,904,420.46` (**+390,717.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,247.97` vs AEMO Baseline `A$64,776.06` (**-8,528.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,327,439.60` (`274.4 MWh`) vs AEMO Baseline `A$1,946,816.07` (`293.8 MWh`) (**+380,623.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.16 | 9.27 | -23.7% |
| QLD1 | 10.80 | 8.10 | -25.0% |
| SA1 | 27.48 | 22.19 | -19.2% |
| TAS1 | 19.83 | 13.69 | -31.0% |
| VIC1 | 23.95 | 17.21 | -28.2% |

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
