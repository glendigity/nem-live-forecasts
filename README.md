# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T00:50:00+11:00`
- **Published (Sydney):** `2026-12-28T00:42:14.941030+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `f2700dc5d9fe8c8f83d44b71569cbcdacfcdc29fdb59cd2742dca91d5402efb3`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-0050.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 123.38 | **113.93** | 102.4 / 114.2 / 125.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.08 | **106.84** | 97.6 / 106.7 / 116.3 | +100.0 MW | +0.0 MW |
| **SA1** | 135.02 | **138.07** | 113.1 / 135.8 / 170.8 | +100.0 MW | +0.0 MW |
| **TAS1** | 116.45 | **110.59** | 96.9 / 110.7 / 123.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 126.05 | **122.50** | 108.0 / 121.9 / 139.1 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5118` (`v3`: 825 · `v4`: 1516 · `v5`: 2777)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,054,647.62` vs AEMO Baseline `A$1,696,724.26` (**+357,923.36**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,017,238.81` vs AEMO Baseline `A$1,661,186.08` (**+356,052.72**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,653.13` vs AEMO Baseline `A$57,179.36` (**-6,526.23**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,087,834.77` (`669.2 MWh`) vs AEMO Baseline `A$1,744,273.22` (`729.5 MWh`) (**+343,561.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.54 | 9.44 | -24.7% |
| QLD1 | 10.63 | 7.98 | -25.0% |
| SA1 | 27.90 | 23.15 | -17.0% |
| TAS1 | 19.00 | 13.18 | -30.6% |
| VIC1 | 22.60 | 16.30 | -27.9% |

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
