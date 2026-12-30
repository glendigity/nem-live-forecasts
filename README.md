# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T23:50:00+11:00`
- **Published (Sydney):** `2026-12-30T23:42:13.241659+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `5aa2e2bdd7ca7aa7d4fc3c62ba729cc6026f23ef721d7fc100bbf6804c30d8cd`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-2350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.79 | **136.10** | 124.6 / 135.7 / 149.1 | +100.0 MW | +0.0 MW |
| **QLD1** | 128.97 | **138.09** | 126.5 / 137.1 / 152.6 | +0.0 MW | +0.0 MW |
| **SA1** | 127.50 | **130.34** | 115.2 / 130.0 / 146.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 119.26 | **120.36** | 106.5 / 120.5 / 133.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 125.17 | **126.24** | 113.4 / 126.0 / 139.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5924` (`v3`: 825 · `v4`: 1516 · `v5`: 3583)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,363,251.94` vs AEMO Baseline `A$1,958,898.10` (**+404,353.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,319,091.32` vs AEMO Baseline `A$1,917,639.09` (**+401,452.23**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$59,372.62` vs AEMO Baseline `A$68,074.93` (**-8,702.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,393,537.77` (`666.7 MWh`) vs AEMO Baseline `A$2,000,661.67` (`670.7 MWh`) (**+392,876.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.11 | 9.32 | -23.1% |
| QLD1 | 11.05 | 8.21 | -25.7% |
| SA1 | 26.99 | 21.82 | -19.1% |
| TAS1 | 19.92 | 13.67 | -31.4% |
| VIC1 | 23.31 | 16.74 | -28.2% |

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
