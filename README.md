# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T08:55:00+11:00`
- **Published (Sydney):** `2027-01-02T08:47:55.564885+11:00` (**`+125s`** before interval start)
- **SHA-256 Digest:** `ed6e2a1efb4067c2f6dd5b678798ecc0b2fe1e5fc78653793819bb4af79b3588`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-0855.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -7.10 | **2.04** | -4.0 / 0.8 / 11.9 | -100.0 MW | +0.0 MW |
| **QLD1** | -6.00 | **-7.78** | -12.2 / -7.6 / -3.9 | +0.0 MW | +0.0 MW |
| **SA1** | -80.00 | **-75.91** | -108.7 / -76.4 / -39.8 | -100.0 MW | -100.0 MW |
| **TAS1** | -10.70 | **-7.17** | -17.0 / -8.5 / 7.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -10.01 | **-9.14** | -17.5 / -9.3 / -0.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6550` (`v3`: 825 · `v4`: 1516 · `v5`: 4209)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,599,642.91` vs AEMO Baseline `A$2,127,441.01` (**+472,201.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,550,715.41` vs AEMO Baseline `A$2,082,204.35` (**+468,511.07**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,965.68` vs AEMO Baseline `A$74,450.10` (**-9,484.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,615,681.09` (`343.3 MWh`) vs AEMO Baseline `A$2,156,654.45` (`348.1 MWh`) (**+459,026.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.61 | 8.97 | -22.8% |
| QLD1 | 10.61 | 7.91 | -25.5% |
| SA1 | 26.09 | 21.11 | -19.1% |
| TAS1 | 18.99 | 13.28 | -30.1% |
| VIC1 | 22.10 | 15.75 | -28.8% |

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
