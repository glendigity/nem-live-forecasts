# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T18:45:00+11:00`
- **Published (Sydney):** `2027-01-02T18:37:13.932506+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `6ff03908eaf65b243074042aeebbcefd8ca08f7cdaa3a81e779e61bc090780a4`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-1845.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 51.00 | **70.77** | 56.5 / 70.6 / 85.5 | +0.0 MW | -100.0 MW |
| **QLD1** | 50.89 | **84.14** | 66.1 / 84.4 / 101.0 | +0.0 MW | -100.0 MW |
| **SA1** | -8.00 | **-6.07** | -15.0 / -6.7 / 4.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.95 | **-1.77** | -11.4 / -3.6 / 14.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -7.51 | **-5.78** | -14.0 / -6.2 / 3.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6650` (`v3`: 825 · `v4`: 1516 · `v5`: 4309)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,630,434.49` vs AEMO Baseline `A$2,146,221.47` (**+484,213.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,580,769.96` vs AEMO Baseline `A$2,100,282.79` (**+480,487.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,748.39` vs AEMO Baseline `A$74,981.38` (**-9,232.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,657,444.14` (`955.9 MWh`) vs AEMO Baseline `A$2,183,981.39` (`923.4 MWh`) (**+473,462.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.52 | 8.93 | -22.5% |
| QLD1 | 10.53 | 7.86 | -25.4% |
| SA1 | 26.21 | 21.46 | -18.1% |
| TAS1 | 18.99 | 13.28 | -30.1% |
| VIC1 | 21.91 | 15.62 | -28.7% |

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
