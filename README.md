# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T09:10:00+11:00`
- **Published (Sydney):** `2026-12-27T09:03:08.862036+11:00` (**`+112s`** before interval start)
- **SHA-256 Digest:** `21e0c3a275f36e453145bb692e3f6c8581d1970fd3dc2836249c9865e78f754d`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-0910.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 8.00 | **12.87** | 7.0 / 12.1 / 21.3 | +0.0 MW | +0.0 MW |
| **QLD1** | -5.00 | **-4.54** | -8.1 / -4.8 / -0.1 | +0.0 MW | +0.0 MW |
| **SA1** | 11.66 | **13.29** | 6.4 / 13.1 / 21.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 17.08 | **27.12** | 18.5 / 25.2 / 42.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **16.73** | 10.8 / 16.4 / 23.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4941` (`v3`: 825 · `v4`: 1516 · `v5`: 2600)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,019,956.11` vs AEMO Baseline `A$1,676,347.41` (**+343,608.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,984,167.73` vs AEMO Baseline `A$1,642,111.23` (**+342,056.50**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,428.88` vs AEMO Baseline `A$55,818.22` (**-6,389.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,028,852.68` (`28.0 MWh`) vs AEMO Baseline `A$1,693,761.86` (`131.1 MWh`) (**+335,090.82**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.64 | 9.48 | -25.0% |
| QLD1 | 10.71 | 8.00 | -25.3% |
| SA1 | 28.60 | 23.72 | -17.1% |
| TAS1 | 19.35 | 13.32 | -31.2% |
| VIC1 | 23.14 | 16.63 | -28.1% |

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
