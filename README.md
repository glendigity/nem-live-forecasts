# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T08:25:00+11:00`
- **Published (Sydney):** `2026-12-19T08:17:08.398485+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `f48c3e2e4788e665ff69e33a02eed4459c4b80352717c7439768d605b43f82bc`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0825.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 61.02 | **84.22** | 59.7 / 82.2 / 114.5 | +0.0 MW | -100.0 MW |
| **QLD1** | 40.62 | **51.95** | 38.1 / 50.7 / 69.4 | +0.0 MW | -100.0 MW |
| **SA1** | -9.11 | **-14.11** | -28.1 / -12.4 / -6.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.97 | **-9.79** | -15.7 / -9.4 / -5.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -7.51 | **-10.81** | -18.6 / -10.1 / -5.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2734` (`v3`: 825 · `v4`: 1516 · `v5`: 393)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,243,038.23` vs AEMO Baseline `A$1,021,063.50` (**+221,974.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,223,244.44` vs AEMO Baseline `A$1,001,036.10` (**+222,208.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,644.63` vs AEMO Baseline `A$36,646.33` (**-5,001.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,247,172.44` (`118.9 MWh`) vs AEMO Baseline `A$1,028,157.59` (`97.0 MWh`) (**+219,014.85**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.14 | 11.20 | -30.6% |
| QLD1 | 14.08 | 10.29 | -26.9% |
| SA1 | 39.83 | 33.50 | -15.9% |
| TAS1 | 15.20 | 11.91 | -21.6% |
| VIC1 | 15.59 | 12.60 | -19.2% |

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
