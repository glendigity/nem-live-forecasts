# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T13:25:00+11:00`
- **Published (Sydney):** `2027-01-02T13:18:18.610521+11:00` (**`+102s`** before interval start)
- **SHA-256 Digest:** `941d72f44f9195e41f5e5c09d07ad210edfff94aa6b1da2205e3c7db8135c582`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-1325.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -5.09 | **-3.13** | -8.1 / -3.3 / 2.2 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.55 | **-7.78** | -12.1 / -7.7 / -3.8 | +0.0 MW | +0.0 MW |
| **SA1** | -189.61 | **-165.21** | -236.6 / -165.3 / -88.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -37.77 | **-28.27** | -41.0 / -29.3 / -11.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -35.68 | **-33.96** | -42.9 / -33.8 / -25.6 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6593` (`v3`: 825 · `v4`: 1516 · `v5`: 4252)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,618,691.29` vs AEMO Baseline `A$2,141,502.48` (**+477,188.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,569,488.52` vs AEMO Baseline `A$2,096,015.28` (**+473,473.25**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,200.62` vs AEMO Baseline `A$74,642.47` (**-9,441.85**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,634,689.14` (`597.1 MWh`) vs AEMO Baseline `A$2,170,657.74` (`507.1 MWh`) (**+464,031.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.56 | 8.94 | -22.7% |
| QLD1 | 10.55 | 7.86 | -25.5% |
| SA1 | 26.02 | 21.08 | -19.0% |
| TAS1 | 18.95 | 13.24 | -30.1% |
| VIC1 | 22.00 | 15.66 | -28.8% |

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
