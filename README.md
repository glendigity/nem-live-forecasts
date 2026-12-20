# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T20:30:00+11:00`
- **Published (Sydney):** `2026-12-20T20:22:12.925089+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `1a59c54ed507e1a1c4d8445569a46312527cbaef4aef149aefd4a57195d98dfb`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-2030.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.77 | **84.80** | 76.5 / 85.4 / 91.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 83.76 | **82.54** | 76.3 / 82.7 / 88.4 | +0.0 MW | +0.0 MW |
| **SA1** | 139.90 | **128.91** | 114.8 / 129.7 / 140.5 | +0.0 MW | +100.0 MW |
| **TAS1** | 115.67 | **111.96** | 103.4 / 112.3 / 119.2 | +100.0 MW | +0.0 MW |
| **VIC1** | 121.77 | **118.42** | 109.0 / 118.4 / 127.8 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3148` (`v3`: 825 · `v4`: 1516 · `v5`: 807)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,328,123.65` vs AEMO Baseline `A$1,086,614.35` (**+241,509.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,305,334.95` vs AEMO Baseline `A$1,063,696.80` (**+241,638.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$35,836.22` vs AEMO Baseline `A$41,206.18` (**-5,369.95**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,367,581.23` (`772.6 MWh`) vs AEMO Baseline `A$1,131,742.72` (`756.2 MWh`) (**+235,838.51**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.11 | 10.81 | -28.4% |
| QLD1 | 13.04 | 9.69 | -25.7% |
| SA1 | 35.78 | 30.10 | -15.9% |
| TAS1 | 15.28 | 11.88 | -22.2% |
| VIC1 | 16.30 | 12.52 | -23.2% |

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
