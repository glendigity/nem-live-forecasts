# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T14:35:00+11:00`
- **Published (Sydney):** `2026-12-20T14:27:31.496153+11:00` (**`+149s`** before interval start)
- **SHA-256 Digest:** `100e2dc85c44871c0a89e50f637b9504719c5f18ddb3dcfe7cfde9b6c141c3f1`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1435.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 59.98 | **56.27** | 46.1 / 56.9 / 64.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 55.55 | **53.11** | 44.5 / 53.3 / 61.1 | +0.0 MW | +0.0 MW |
| **SA1** | -4.22 | **-2.36** | -10.6 / -2.3 / 5.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -157.83 | **-22.32** | -101.2 / -21.1 / 47.9 | +100.0 MW | +0.0 MW |
| **VIC1** | -315.93 | **-36.59** | -140.3 / -27.9 / 27.0 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3077` (`v3`: 825 · `v4`: 1516 · `v5`: 736)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,750.78` vs AEMO Baseline `A$1,077,241.76` (**+226,509.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,798.17` vs AEMO Baseline `A$1,055,061.24` (**+226,736.92**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,814.13` vs AEMO Baseline `A$38,975.62` (**-5,161.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,317,197.16` (`336.2 MWh`) vs AEMO Baseline `A$1,089,543.04` (`427.8 MWh`) (**+227,654.12**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.23 | 10.85 | -28.8% |
| QLD1 | 13.16 | 9.74 | -25.9% |
| SA1 | 36.14 | 30.54 | -15.5% |
| TAS1 | 14.61 | 11.51 | -21.2% |
| VIC1 | 15.15 | 12.21 | -19.4% |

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
