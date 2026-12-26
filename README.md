# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T22:35:00+11:00`
- **Published (Sydney):** `2026-12-26T22:27:11.258988+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `2c0998826ab6ea45c4354af6587d6f7d497f7e9e7002fd164351b0580314f804`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-2235.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 97.90 | **92.20** | 84.6 / 92.5 / 99.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 83.82 | **85.29** | 78.9 / 85.2 / 91.9 | +0.0 MW | +0.0 MW |
| **SA1** | 89.18 | **88.80** | 79.9 / 88.8 / 97.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 88.26 | **85.90** | 79.1 / 86.2 / 91.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 85.21 | **82.43** | 74.9 / 82.6 / 89.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4815` (`v3`: 825 · `v4`: 1516 · `v5`: 2474)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,941,621.09` vs AEMO Baseline `A$1,621,254.04` (**+320,367.05**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,906,788.58` vs AEMO Baseline `A$1,587,722.67` (**+319,065.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,082.43` vs AEMO Baseline `A$55,272.30` (**-6,189.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,995,469.44` (`931.0 MWh`) vs AEMO Baseline `A$1,672,254.11` (`812.0 MWh`) (**+323,215.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.80 | 9.58 | -25.1% |
| QLD1 | 10.81 | 8.09 | -25.2% |
| SA1 | 29.08 | 24.15 | -17.0% |
| TAS1 | 19.70 | 13.52 | -31.4% |
| VIC1 | 23.55 | 16.90 | -28.2% |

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
