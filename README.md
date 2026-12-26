# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T10:40:00+11:00`
- **Published (Sydney):** `2026-12-27T10:33:12.176330+11:00` (**`+108s`** before interval start)
- **SHA-256 Digest:** `d2be10ea5a42fe63b8f85fa42b37137e13e257356adadf0e38dfab5435e7c26d`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-1040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 1.20 | **4.56** | -0.2 / 4.1 / 10.9 | -100.0 MW | +0.0 MW |
| **QLD1** | -6.00 | **-7.14** | -10.8 / -7.1 / -3.4 | +0.0 MW | +0.0 MW |
| **SA1** | -30.01 | **-5.89** | -23.2 / -7.5 / 16.2 | +100.0 MW | -100.0 MW |
| **TAS1** | -3.42 | **-1.53** | -6.5 / -2.1 / 5.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -3.21 | **-0.55** | -5.4 / -1.1 / 6.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4953` (`v3`: 825 · `v4`: 1516 · `v5`: 2612)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,019,790.37` vs AEMO Baseline `A$1,676,071.99` (**+343,718.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,983,976.99` vs AEMO Baseline `A$1,641,810.81` (**+342,166.18**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,477.97` vs AEMO Baseline `A$55,896.10` (**-6,418.12**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,032,016.51` (`51.1 MWh`) vs AEMO Baseline `A$1,696,471.60` (`154.1 MWh`) (**+335,544.91**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.62 | 9.47 | -24.9% |
| QLD1 | 10.69 | 7.99 | -25.3% |
| SA1 | 28.54 | 23.67 | -17.1% |
| TAS1 | 19.32 | 13.29 | -31.2% |
| VIC1 | 23.09 | 16.60 | -28.1% |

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
