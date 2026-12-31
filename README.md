# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T11:20:00+11:00`
- **Published (Sydney):** `2026-12-31T11:13:27.612361+11:00` (**`+93s`** before interval start)
- **SHA-256 Digest:** `014e79dd906da8ab780e8b99cf2bf219bfeb36b37d90baf044f5bc671b0b1d59`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1120.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 86.44 | **90.16** | 78.9 / 89.0 / 104.7 | +100.0 MW | +0.0 MW |
| **QLD1** | 53.31 | **47.36** | 36.3 / 47.1 / 59.2 | +0.0 MW | +0.0 MW |
| **SA1** | -175.35 | **-108.07** | -239.2 / -91.5 / -20.1 | -100.0 MW | -100.0 MW |
| **TAS1** | 50.10 | **43.25** | 24.6 / 44.2 / 58.4 | +0.0 MW | +100.0 MW |
| **VIC1** | 46.89 | **38.33** | 19.7 / 38.3 / 56.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6057` (`v3`: 825 · `v4`: 1516 · `v5`: 3716)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,407,637.99` vs AEMO Baseline `A$2,017,668.03` (**+389,969.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,362,462.46` vs AEMO Baseline `A$1,975,520.65` (**+386,941.81**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,063.16` vs AEMO Baseline `A$69,868.72` (**-8,805.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,430,477.72` (`486.5 MWh`) vs AEMO Baseline `A$2,034,291.76` (`225.5 MWh`) (**+396,185.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.02 | 9.23 | -23.2% |
| QLD1 | 10.93 | 8.12 | -25.7% |
| SA1 | 26.73 | 21.61 | -19.1% |
| TAS1 | 19.79 | 13.65 | -31.0% |
| VIC1 | 23.05 | 16.55 | -28.2% |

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
