# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T03:05:00+11:00`
- **Published (Sydney):** `2026-12-28T02:57:19.096166+11:00` (**`+161s`** before interval start)
- **SHA-256 Digest:** `d8ee1fd42843a2a69d95aa402ca97203818fe762ae1eba62171bced6d2a1277d`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-0305.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 127.51 | **117.50** | 107.5 / 118.0 / 126.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **105.63** | 98.0 / 105.5 / 113.5 | +0.0 MW | +0.0 MW |
| **SA1** | 146.49 | **139.73** | 120.7 / 139.5 / 159.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 125.26 | **112.96** | 99.5 / 114.0 / 123.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 135.58 | **126.32** | 112.9 / 126.5 / 139.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5142` (`v3`: 825 · `v4`: 1516 · `v5`: 2801)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,088,397.98` vs AEMO Baseline `A$1,719,445.10` (**+368,952.88**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,050,689.36` vs AEMO Baseline `A$1,683,723.59` (**+366,965.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,707.80` vs AEMO Baseline `A$57,266.59` (**-6,558.79**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,087,459.04` (`360.7 MWh`) vs AEMO Baseline `A$1,745,010.55` (`530.6 MWh`) (**+342,448.49**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.52 | 9.43 | -24.7% |
| QLD1 | 10.61 | 7.97 | -24.9% |
| SA1 | 27.84 | 23.10 | -17.0% |
| TAS1 | 18.96 | 13.17 | -30.5% |
| VIC1 | 22.55 | 16.27 | -27.8% |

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
