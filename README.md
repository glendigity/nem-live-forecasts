# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T05:10:00+11:00`
- **Published (Sydney):** `2026-12-28T05:02:12.610250+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `76d7ba2b5be27de8cb2d5ad70e654a3ac652afbfb338f354c315af8728a7cdf6`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-0510.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.14 | **115.83** | 102.8 / 116.4 / 127.6 | +0.0 MW | +100.0 MW |
| **QLD1** | 105.10 | **104.96** | 95.5 / 104.9 / 114.7 | +0.0 MW | +100.0 MW |
| **SA1** | 173.00 | **146.79** | 118.3 / 146.4 / 177.0 | +100.0 MW | +100.0 MW |
| **TAS1** | 110.22 | **105.13** | 97.0 / 105.5 / 111.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 152.41 | **129.81** | 113.0 / 130.3 / 145.3 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5165` (`v3`: 825 · `v4`: 1516 · `v5`: 2824)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,095,883.95` vs AEMO Baseline `A$1,723,194.10` (**+372,689.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,058,118.25` vs AEMO Baseline `A$1,687,447.59` (**+370,670.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,952.36` vs AEMO Baseline `A$57,911.48` (**-6,959.12**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,086,936.09` (`298.8 MWh`) vs AEMO Baseline `A$1,746,488.53` (`503.5 MWh`) (**+340,447.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.49 | 9.42 | -24.6% |
| QLD1 | 10.58 | 7.95 | -24.9% |
| SA1 | 27.79 | 23.05 | -17.1% |
| TAS1 | 18.93 | 13.14 | -30.6% |
| VIC1 | 22.51 | 16.24 | -27.9% |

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
