# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T22:55:00+11:00`
- **Published (Sydney):** `2027-01-01T22:47:12.281775+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `562aedb23dda69f60330dc4f38f19a72d94d386ece93471633770cd48d976484`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-2255.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 79.95 | **76.74** | 69.6 / 76.9 / 83.5 | +100.0 MW | +0.0 MW |
| **QLD1** | 76.00 | **77.34** | 70.6 / 77.3 / 84.3 | +0.0 MW | +100.0 MW |
| **SA1** | 76.75 | **76.50** | 68.2 / 76.4 / 85.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 83.24 | **81.84** | 74.1 / 82.1 / 88.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 81.68 | **79.37** | 71.7 / 79.5 / 86.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6432` (`v3`: 825 · `v4`: 1516 · `v5`: 4091)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,554,855.19` vs AEMO Baseline `A$2,097,598.16` (**+457,257.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,506,843.70` vs AEMO Baseline `A$2,053,011.50` (**+453,832.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,834.92` vs AEMO Baseline `A$72,643.05` (**-8,808.13**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,599,026.54` (`850.0 MWh`) vs AEMO Baseline `A$2,154,337.25` (`852.4 MWh`) (**+444,689.30**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.69 | 9.05 | -22.6% |
| QLD1 | 10.71 | 7.99 | -25.4% |
| SA1 | 26.44 | 21.38 | -19.1% |
| TAS1 | 19.21 | 13.43 | -30.1% |
| VIC1 | 22.37 | 15.95 | -28.7% |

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
