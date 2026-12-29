# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T19:40:00+11:00`
- **Published (Sydney):** `2026-12-29T19:32:11.066906+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `dcc543e3772d903bf5a839a6f66d143b78f58263459abec2ce430297c7f557ae`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-1940.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 130.04 | **131.87** | 115.9 / 131.8 / 148.7 | +100.0 MW | +0.0 MW |
| **QLD1** | 274.50 | **298.90** | 245.1 / 296.7 / 360.9 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-20.89** | -39.6 / -19.5 / -5.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **49.31** | -5.3 / 31.5 / 156.5 | +100.0 MW | +0.0 MW |
| **VIC1** | -57.45 | **49.87** | 9.8 / 45.3 / 92.5 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5605` (`v3`: 825 · `v4`: 1516 · `v5`: 3264)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,294,615.05` vs AEMO Baseline `A$1,896,807.02` (**+397,808.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,252,725.56` vs AEMO Baseline `A$1,857,509.53` (**+395,216.03**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,471.55` vs AEMO Baseline `A$63,352.12` (**-7,880.58**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,291,041.36` (`471.2 MWh`) vs AEMO Baseline `A$1,919,053.96` (`613.1 MWh`) (**+371,987.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.22 | 9.31 | -23.8% |
| QLD1 | 10.72 | 8.00 | -25.3% |
| SA1 | 27.74 | 22.40 | -19.3% |
| TAS1 | 19.56 | 13.57 | -30.6% |
| VIC1 | 23.88 | 17.32 | -27.4% |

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
