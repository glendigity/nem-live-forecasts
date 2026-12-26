# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T05:35:00+11:00`
- **Published (Sydney):** `2026-12-27T05:27:13.971918+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `22b6c07cd7200141daf9b31fde388521c54556649c474383d255bd2b93c21491`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-0535.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.40 | **98.72** | 89.7 / 98.9 / 107.5 | +100.0 MW | +0.0 MW |
| **QLD1** | 85.23 | **87.49** | 80.2 / 87.3 / 95.3 | +100.0 MW | +0.0 MW |
| **SA1** | 154.54 | **151.58** | 122.5 / 150.7 / 184.4 | +100.0 MW | +100.0 MW |
| **TAS1** | 125.08 | **115.49** | 95.3 / 116.1 / 134.3 | +0.0 MW | +100.0 MW |
| **VIC1** | 135.39 | **130.15** | 112.5 / 129.8 / 149.2 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4896` (`v3`: 825 · `v4`: 1516 · `v5`: 2555)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,970,064.61` vs AEMO Baseline `A$1,628,079.84` (**+341,984.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,934,907.10` vs AEMO Baseline `A$1,594,481.80` (**+340,425.30**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,332.86` vs AEMO Baseline `A$55,552.63` (**-6,219.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,993,721.26` (`578.5 MWh`) vs AEMO Baseline `A$1,673,816.54` (`739.6 MWh`) (**+319,904.72**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.66 | 9.51 | -24.9% |
| QLD1 | 10.73 | 8.02 | -25.3% |
| SA1 | 28.77 | 23.86 | -17.0% |
| TAS1 | 19.43 | 13.35 | -31.3% |
| VIC1 | 23.25 | 16.70 | -28.2% |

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
