# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T19:15:00+11:00`
- **Published (Sydney):** `2026-12-29T19:08:04.137723+11:00` (**`+116s`** before interval start)
- **SHA-256 Digest:** `66cb8b0fc2ed7043d8538f3093039a06baa4336bb7586b0f92bde120c2e4fcc0`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-1915.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 140.37 | **133.04** | 117.5 / 133.2 / 148.3 | +100.0 MW | +0.0 MW |
| **QLD1** | 298.50 | **300.00** | 248.9 / 297.9 / 358.1 | +100.0 MW | +0.0 MW |
| **SA1** | -20.00 | **-37.93** | -75.1 / -36.1 / -3.9 | +0.0 MW | -100.0 MW |
| **TAS1** | -58.91 | **48.66** | -17.6 / 40.2 / 129.3 | +100.0 MW | -100.0 MW |
| **VIC1** | -56.00 | **39.76** | -0.9 / 39.9 / 72.8 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5601` (`v3`: 825 · `v4`: 1516 · `v5`: 3260)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,282,102.57` vs AEMO Baseline `A$1,892,757.59` (**+389,344.98**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,240,321.41` vs AEMO Baseline `A$1,853,527.03` (**+386,794.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,316.32` vs AEMO Baseline `A$63,110.36` (**-7,794.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,292,455.50` (`571.9 MWh`) vs AEMO Baseline `A$1,916,953.96` (`651.7 MWh`) (**+375,501.54**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.21 | 9.31 | -23.8% |
| QLD1 | 10.69 | 8.00 | -25.2% |
| SA1 | 27.75 | 22.41 | -19.2% |
| TAS1 | 19.52 | 13.56 | -30.5% |
| VIC1 | 23.84 | 17.31 | -27.4% |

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
