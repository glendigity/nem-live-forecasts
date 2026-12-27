# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T09:00:00+11:00`
- **Published (Sydney):** `2026-12-28T08:52:13.711383+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `bdc1f46cfea018fc185932a86917a0425ab805935a23c86b8def6248890768bb`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-0900.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 53.11 | **58.99** | 48.0 / 58.5 / 71.9 | +100.0 MW | +0.0 MW |
| **QLD1** | 46.05 | **47.33** | 34.6 / 47.3 / 60.7 | +0.0 MW | +0.0 MW |
| **SA1** | -20.00 | **-1.56** | -15.7 / -3.7 / 19.5 | +0.0 MW | -100.0 MW |
| **TAS1** | 44.31 | **37.73** | 20.4 / 38.8 / 52.2 | +0.0 MW | -100.0 MW |
| **VIC1** | 39.81 | **31.51** | 18.6 / 31.6 / 44.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5203` (`v3`: 825 · `v4`: 1516 · `v5`: 2862)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,123,832.43` vs AEMO Baseline `A$1,745,195.35` (**+378,637.08**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,085,758.59` vs AEMO Baseline `A$1,709,207.18` (**+376,551.41**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,058.26` vs AEMO Baseline `A$58,171.07` (**-7,112.81**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,129,941.03` (`64.9 MWh`) vs AEMO Baseline `A$1,764,383.53` (`291.6 MWh`) (**+365,557.50**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.49 | 9.40 | -24.8% |
| QLD1 | 10.56 | 7.93 | -24.9% |
| SA1 | 27.73 | 22.93 | -17.3% |
| TAS1 | 18.88 | 13.11 | -30.6% |
| VIC1 | 22.49 | 16.17 | -28.1% |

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
