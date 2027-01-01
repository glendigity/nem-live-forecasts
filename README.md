# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T08:45:00+11:00`
- **Published (Sydney):** `2027-01-02T08:37:58.085545+11:00` (**`+122s`** before interval start)
- **SHA-256 Digest:** `09031bc6d96340c750b39d5316416e8e93ed3f6a9724e42531c0cde77ef2e87f`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-0845.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 2.90 | **6.71** | 1.7 / 6.1 / 13.5 | +0.0 MW | +100.0 MW |
| **QLD1** | -6.00 | **-7.30** | -11.5 / -7.2 / -3.5 | +0.0 MW | +0.0 MW |
| **SA1** | -68.10 | **-72.11** | -105.6 / -71.6 / -38.0 | -100.0 MW | -100.0 MW |
| **TAS1** | -8.55 | **-6.19** | -13.4 / -7.1 / 4.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.00 | **-8.27** | -14.5 / -8.3 / -2.0 | +0.0 MW | +0.0 MW |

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
