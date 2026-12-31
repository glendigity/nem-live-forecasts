# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T19:20:00+11:00`
- **Published (Sydney):** `2026-12-31T19:12:17.559856+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `27f7b4e0e16df542b53a6ec8bff1f6e02c1259a505f20a3e3bf801b227541cd0`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1920.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 75.74 | **78.47** | 69.5 / 78.1 / 88.6 | +0.0 MW | -100.0 MW |
| **QLD1** | 116.49 | **118.36** | 107.8 / 118.2 / 129.1 | +0.0 MW | +0.0 MW |
| **SA1** | -20.00 | **-5.73** | -22.5 / -9.9 / 24.0 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-2.07** | -10.4 / -3.9 / 12.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.88 | **-3.95** | -10.5 / -4.8 / 5.4 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6139` (`v3`: 825 · `v4`: 1516 · `v5`: 3798)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,452,586.76` vs AEMO Baseline `A$2,041,506.70` (**+411,080.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,406,594.72` vs AEMO Baseline `A$1,998,400.19` (**+408,194.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,673.64` vs AEMO Baseline `A$70,533.75` (**-8,860.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,483,680.24` (`910.7 MWh`) vs AEMO Baseline `A$2,083,282.63` (`909.1 MWh`) (**+400,397.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.98 | 9.26 | -22.7% |
| QLD1 | 10.97 | 8.18 | -25.4% |
| SA1 | 26.78 | 21.78 | -18.7% |
| TAS1 | 19.68 | 13.67 | -30.5% |
| VIC1 | 22.87 | 16.43 | -28.2% |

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
