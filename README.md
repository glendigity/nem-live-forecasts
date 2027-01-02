# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T12:00:00+11:00`
- **Published (Sydney):** `2027-01-02T11:52:44.135922+11:00` (**`+136s`** before interval start)
- **SHA-256 Digest:** `74026e7c98727d13907367fefd2968ce85e6ee728f6c11b042e7f3a7173860af`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-1200.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -9.18 | **-2.47** | -7.8 / -3.2 / 5.2 | +0.0 MW | +0.0 MW |
| **QLD1** | -7.81 | **-8.40** | -12.6 / -8.4 / -4.2 | +0.0 MW | +0.0 MW |
| **SA1** | -133.91 | **-104.57** | -163.5 / -102.0 / -50.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.96 | **-15.48** | -29.9 / -14.5 / -4.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -28.57 | **-24.99** | -35.0 / -25.4 / -13.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6578` (`v3`: 825 · `v4`: 1516 · `v5`: 4237)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,618,034.45` vs AEMO Baseline `A$2,140,016.15` (**+478,018.30**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,568,848.36` vs AEMO Baseline `A$2,094,570.61` (**+474,277.75**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,128.49` vs AEMO Baseline `A$74,593.64` (**-9,465.15**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,634,058.57` (`581.7 MWh`) vs AEMO Baseline `A$2,169,036.25` (`468.7 MWh`) (**+465,022.32**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.58 | 8.95 | -22.7% |
| QLD1 | 10.57 | 7.88 | -25.5% |
| SA1 | 26.02 | 21.08 | -19.0% |
| TAS1 | 18.94 | 13.25 | -30.0% |
| VIC1 | 22.02 | 15.69 | -28.8% |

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
