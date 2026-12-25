# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T11:35:00+11:00`
- **Published (Sydney):** `2026-12-25T11:27:24.125567+11:00` (**`+156s`** before interval start)
- **SHA-256 Digest:** `7c18f4f4b2d772479cf0de99ffbcdb20aff51a1dd127ad205b81b04c6b194c58`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1135.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 21.41 | **25.79** | 15.8 / 24.6 / 39.9 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.56 | **-9.25** | -12.9 / -9.1 / -6.1 | +0.0 MW | +0.0 MW |
| **SA1** | -49.49 | **-52.04** | -63.8 / -51.3 / -43.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -6.49 | **-54.25** | -90.3 / -51.9 / -22.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -68.41 | **-65.28** | -74.4 / -65.3 / -56.4 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4432` (`v3`: 825 · `v4`: 1516 · `v5`: 2091)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,902,029.97` vs AEMO Baseline `A$1,590,497.45` (**+311,532.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,869,300.24` vs AEMO Baseline `A$1,558,756.76` (**+310,543.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,987.22` vs AEMO Baseline `A$53,112.56` (**-6,125.34**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,916,704.65` (`524.5 MWh`) vs AEMO Baseline `A$1,611,882.16` (`415.2 MWh`) (**+304,822.49**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.16 | 9.78 | -25.7% |
| QLD1 | 11.31 | 8.42 | -25.6% |
| SA1 | 31.11 | 25.79 | -17.1% |
| TAS1 | 19.32 | 13.73 | -28.9% |
| VIC1 | 24.85 | 17.81 | -28.3% |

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
