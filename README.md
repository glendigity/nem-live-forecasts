# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T08:50:00+11:00`
- **Published (Sydney):** `2026-12-24T08:42:11.807457+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `c2b6b16c4075307c571cc89f6d88d6db24710058d19cb877d76b63895ac27102`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-0850.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 18.88 | **24.90** | 17.8 / 23.8 / 35.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 17.48 | **22.62** | 16.1 / 21.4 / 33.1 | -100.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-0.61** | -9.5 / -2.3 / 14.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.03 | **-9.84** | -17.2 / -9.9 / -2.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.62 | **-9.99** | -15.9 / -9.7 / -5.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4130` (`v3`: 825 · `v4`: 1516 · `v5`: 1789)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,860,013.54` vs AEMO Baseline `A$1,561,705.23` (**+298,308.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,829,078.62` vs AEMO Baseline `A$1,531,305.37` (**+297,773.25**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,467.04` vs AEMO Baseline `A$51,608.30` (**-6,141.27**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,874,210.94` (`350.5 MWh`) vs AEMO Baseline `A$1,582,530.24` (`261.7 MWh`) (**+291,680.70**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.46 | 9.88 | -26.6% |
| QLD1 | 11.56 | 8.62 | -25.4% |
| SA1 | 32.98 | 27.25 | -17.4% |
| TAS1 | 19.53 | 13.77 | -29.5% |
| VIC1 | 25.45 | 18.24 | -28.3% |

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
