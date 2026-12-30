# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T22:15:00+11:00`
- **Published (Sydney):** `2026-12-30T22:07:13.684106+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `b92baa3fcdcc188c3699d4ab40fb4f42052fb38ac82d5dccea5033728bcdac28`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-2215.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 126.00 | **124.61** | 113.6 / 124.0 / 137.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 156.43 | **154.95** | 133.7 / 153.9 / 179.5 | +0.0 MW | +100.0 MW |
| **SA1** | 115.45 | **116.27** | 103.2 / 116.0 / 130.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 107.25 | **105.02** | 92.9 / 105.4 / 115.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 111.88 | **110.47** | 99.0 / 110.3 / 122.3 | +0.0 MW | +0.0 MW |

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
