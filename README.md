# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T10:55:00+11:00`
- **Published (Sydney):** `2026-12-30T10:47:49.218316+11:00` (**`+131s`** before interval start)
- **SHA-256 Digest:** `8cfcbc19f842580baa7fcdbf2f8e25f3529a47dde8d26d4b656999c2bab6129a`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1055.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.39 | **111.34** | 98.5 / 110.2 / 128.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 89.65 | **93.04** | 83.5 / 92.2 / 105.5 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-9.58** | -15.9 / -9.4 / -4.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-8.22** | -13.2 / -8.5 / -2.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -7.51 | **-7.21** | -13.5 / -7.5 / 0.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5776` (`v3`: 825 · `v4`: 1516 · `v5`: 3435)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,335,667.05` vs AEMO Baseline `A$1,943,876.18` (**+391,790.87**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,734.40` vs AEMO Baseline `A$1,903,636.06` (**+389,098.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,611.36` vs AEMO Baseline `A$65,239.64` (**-8,628.28**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,338,546.26` (`284.5 MWh`) vs AEMO Baseline `A$1,955,448.63` (`233.0 MWh`) (**+383,097.63**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.08 | 9.25 | -23.5% |
| QLD1 | 10.74 | 8.06 | -25.0% |
| SA1 | 27.52 | 22.25 | -19.2% |
| TAS1 | 20.06 | 13.75 | -31.4% |
| VIC1 | 23.69 | 17.02 | -28.2% |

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
