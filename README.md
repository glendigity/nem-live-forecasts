# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T15:00:00+11:00`
- **Published (Sydney):** `2026-12-18T14:52:13.282846+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `2396884c45dcaa78a2c71b8b1c54c7fff100a2bcd0d292f9a6c591e76e0067c5`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1500.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 63.04 | **76.87** | 59.5 / 75.6 / 98.0 | -100.0 MW | -100.0 MW |
| **QLD1** | 100.73 | **149.09** | 101.8 / 144.8 / 207.1 | +0.0 MW | -100.0 MW |
| **SA1** | -7.01 | **-10.21** | -18.2 / -9.3 / -5.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -26.79 | **-32.41** | -55.8 / -30.8 / -14.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -24.93 | **-33.49** | -47.3 / -32.1 / -24.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2530` (`v3`: 825 · `v4`: 1516 · `v5`: 189)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,178,054.80` vs AEMO Baseline `A$975,328.04` (**+202,726.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,159,657.03` vs AEMO Baseline `A$956,434.88` (**+203,222.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,689.06` vs AEMO Baseline `A$35,528.60` (**-4,839.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,184,658.70` (`332.2 MWh`) vs AEMO Baseline `A$974,824.87` (`440.4 MWh`) (**+209,833.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.29 | 11.26 | -30.9% |
| QLD1 | 14.27 | 10.45 | -26.8% |
| SA1 | 42.31 | 35.62 | -15.8% |
| TAS1 | 15.58 | 12.07 | -22.5% |
| VIC1 | 15.67 | 12.64 | -19.3% |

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
