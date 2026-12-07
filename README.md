# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-07T14:00:00+11:00`
- **Published (Sydney):** `2026-12-07T13:52:10.229810+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `334f83d55ce8af2572b5a18afaedb7c14ff52a1884620beb411138894fb16430`
- **DigiCert Timestamp Proof:** `receipts/20261207/seal-20261207-1400.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 102.20 | **110.78** | 75.7 / 107.9 / 156.5 | +0.0 MW | -100.0 MW |
| **QLD1** | 86.11 | **82.88** | 62.2 / 84.7 / 97.4 | +0.0 MW | +0.0 MW |
| **SA1** | -98.91 | **-105.56** | -159.7 / -95.6 / -88.9 | +100.0 MW | +100.0 MW |
| **TAS1** | -16.31 | **-28.31** | -53.1 / -25.6 / -11.2 | +0.0 MW | -100.0 MW |
| **VIC1** | -45.00 | **-46.62** | -56.3 / -45.3 / -41.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Strictly Pre-Outcome Intervals)

- **Last updated (Sydney):** `2026-12-07 13:34 AEDT`
- **Settled pre-outcome intervals:** `126`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$49,428.66` vs AEMO Baseline `A$49,353.82` (**+74.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$48,478.62` vs AEMO Baseline `A$48,225.72` (**+252.90**)
- **Mark-to-Market Net P&L (incl. SoC inventory):** NEM PricePredict `A$40,410.88` (`484.5 MWh`) vs AEMO Baseline `A$35,347.31` (`448.8 MWh`) (**+5,063.57**)

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.63 | 6.42 | -39.6% |
| QLD1 | 7.95 | 6.27 | -21.2% |
| SA1 | 52.11 | 14.22 | -72.7% |
| TAS1 | 12.93 | 6.35 | -50.8% |
| VIC1 | 12.66 | 4.87 | -61.5% |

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
