# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T01:55:00+11:00`
- **Published (Sydney):** `2026-12-28T01:47:09.707726+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `7c8ea9c7ccdbfe3a503d3be0498b2f3317d8472f1c3bea0fd9449de23e1fb651`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-0155.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.71 | **122.64** | 113.0 / 123.0 / 131.4 | +0.0 MW | +100.0 MW |
| **QLD1** | 108.28 | **111.51** | 103.8 / 111.3 / 119.9 | +0.0 MW | +0.0 MW |
| **SA1** | 128.19 | **134.69** | 115.5 / 133.1 / 159.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 116.12 | **114.04** | 102.0 / 114.4 / 124.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 125.69 | **124.13** | 112.0 / 124.0 / 136.8 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5130` (`v3`: 825 · `v4`: 1516 · `v5`: 2789)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,076,996.66` vs AEMO Baseline `A$1,714,113.76` (**+362,882.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,039,396.18` vs AEMO Baseline `A$1,678,433.91` (**+360,962.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,696.09` vs AEMO Baseline `A$57,229.03` (**-6,532.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,087,932.25` (`461.3 MWh`) vs AEMO Baseline `A$1,745,492.70` (`575.8 MWh`) (**+342,439.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.53 | 9.43 | -24.7% |
| QLD1 | 10.62 | 7.97 | -25.0% |
| SA1 | 27.87 | 23.13 | -17.0% |
| TAS1 | 18.98 | 13.18 | -30.6% |
| VIC1 | 22.57 | 16.29 | -27.9% |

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
