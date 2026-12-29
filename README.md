# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T20:50:00+11:00`
- **Published (Sydney):** `2026-12-29T20:42:40.836178+11:00` (**`+140s`** before interval start)
- **SHA-256 Digest:** `493729802ee3ece75197df113f1b102c1cbfc56ecf2b47c4aa415e69c4276291`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-2050.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 133.66 | **128.14** | 106.5 / 127.9 / 151.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 218.50 | **227.50** | 188.1 / 224.7 / 275.6 | +0.0 MW | +0.0 MW |
| **SA1** | -5.50 | **-4.14** | -24.5 / -4.7 / 19.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -56.96 | **-10.02** | -47.1 / -18.7 / 50.7 | -100.0 MW | -100.0 MW |
| **VIC1** | -28.41 | **2.78** | -23.1 / 2.1 / 29.3 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5617` (`v3`: 825 · `v4`: 1516 · `v5`: 3276)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,324,157.13` vs AEMO Baseline `A$1,914,452.33` (**+409,704.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,282,042.80` vs AEMO Baseline `A$1,874,971.50` (**+407,071.29**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,558.96` vs AEMO Baseline `A$63,532.06` (**-7,973.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,306,094.91` (`294.7 MWh`) vs AEMO Baseline `A$1,933,818.35` (`464.4 MWh`) (**+372,276.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.23 | 9.32 | -23.8% |
| QLD1 | 10.72 | 8.02 | -25.2% |
| SA1 | 27.74 | 22.38 | -19.3% |
| TAS1 | 19.60 | 13.59 | -30.6% |
| VIC1 | 24.07 | 17.41 | -27.7% |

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
