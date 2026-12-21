# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T08:30:00+11:00`
- **Published (Sydney):** `2026-12-22T08:22:53.562696+11:00` (**`+127s`** before interval start)
- **SHA-256 Digest:** `499164e8bb170c47d7bc834ee2fb80145a3262ac603eafab76549d84a9f36141`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-0830.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 53.11 | **60.83** | 49.5 / 60.1 / 74.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **65.00** | 57.8 / 64.8 / 72.8 | +0.0 MW | +0.0 MW |
| **SA1** | -8.38 | **-6.41** | -13.4 / -6.3 / 0.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.90 | **-0.19** | -11.0 / -2.2 / 18.0 | +0.0 MW | -100.0 MW |
| **VIC1** | -230.15 | **34.65** | -54.0 / 30.9 / 108.2 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3569` (`v3`: 825 · `v4`: 1516 · `v5`: 1228)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,511,106.08` vs AEMO Baseline `A$1,260,382.16` (**+250,723.93**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,485,263.17` vs AEMO Baseline `A$1,234,614.37` (**+250,648.80**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,957.10` vs AEMO Baseline `A$44,918.97` (**-5,961.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,516,708.41` (`327.2 MWh`) vs AEMO Baseline `A$1,266,238.97` (`250.6 MWh`) (**+250,469.44**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.39 | 10.32 | -28.3% |
| QLD1 | 12.31 | 9.11 | -26.0% |
| SA1 | 33.79 | 27.82 | -17.7% |
| TAS1 | 16.28 | 12.53 | -23.1% |
| VIC1 | 17.72 | 13.07 | -26.2% |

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
