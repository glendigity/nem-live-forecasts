# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T22:35:00+11:00`
- **Published (Sydney):** `2026-12-30T22:27:15.955747+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `02a78ff377cece6ce7a605b0a82ff75dd4e39df31a33d6f9e0ee4b27a70e8459`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-2235.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 116.59 | **119.83** | 110.4 / 119.1 / 131.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 139.50 | **150.62** | 132.3 / 148.9 / 174.5 | +0.0 MW | +0.0 MW |
| **SA1** | 104.27 | **110.97** | 98.1 / 110.5 / 125.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 98.50 | **100.52** | 90.8 / 100.5 / 110.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 102.74 | **105.86** | 96.0 / 105.5 / 116.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5906` (`v3`: 825 · `v4`: 1516 · `v5`: 3565)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,352,750.44` vs AEMO Baseline `A$1,952,333.14` (**+400,417.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,308,673.16` vs AEMO Baseline `A$1,911,124.12` (**+397,549.03**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,871.56` vs AEMO Baseline `A$67,514.93` (**-8,643.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,394,148.21` (`740.3 MWh`) vs AEMO Baseline `A$2,000,958.11` (`708.2 MWh`) (**+393,190.10**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.13 | 9.33 | -23.1% |
| QLD1 | 10.97 | 8.15 | -25.7% |
| SA1 | 27.03 | 21.87 | -19.1% |
| TAS1 | 19.96 | 13.69 | -31.4% |
| VIC1 | 23.35 | 16.78 | -28.2% |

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
