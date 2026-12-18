# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T03:50:00+11:00`
- **Published (Sydney):** `2026-12-19T03:42:06.925845+11:00` (**`+174s`** before interval start)
- **SHA-256 Digest:** `77bc28dbf32ca550203de63642ce26c77e51efb96d9bd91b4115ff84d55be548`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 126.00 | **114.70** | 103.2 / 115.2 / 124.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.08 | **103.36** | 95.1 / 103.4 / 111.4 | +0.0 MW | +0.0 MW |
| **SA1** | 101.43 | **93.25** | 79.1 / 94.0 / 104.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 104.28 | **88.00** | 67.5 / 90.2 / 101.3 | +0.0 MW | +100.0 MW |
| **VIC1** | 96.74 | **71.32** | 47.9 / 73.1 / 89.5 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2682` (`v3`: 825 · `v4`: 1516 · `v5`: 341)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,242,782.09` vs AEMO Baseline `A$1,013,106.79` (**+229,675.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,223,117.88` vs AEMO Baseline `A$993,275.86` (**+229,842.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,495.80` vs AEMO Baseline `A$36,467.92` (**-4,972.12**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,215,184.48` (`58.8 MWh`) vs AEMO Baseline `A$998,643.14` (`159.6 MWh`) (**+216,541.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.25 | 11.30 | -30.4% |
| QLD1 | 14.27 | 10.42 | -27.0% |
| SA1 | 40.48 | 33.95 | -16.1% |
| TAS1 | 15.35 | 11.97 | -22.0% |
| VIC1 | 15.54 | 12.52 | -19.4% |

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
