# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T04:10:00+11:00`
- **Published (Sydney):** `2026-12-11T04:02:11.321140+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `cab3918796881ae52d825ad533eed5faf3ac12ed4af8da7417688ba470dfaf29`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-0410.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 143.44 | **144.74** | 126.6 / 144.8 / 162.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 130.87 | **140.40** | 124.4 / 139.6 / 158.2 | +0.0 MW | -100.0 MW |
| **SA1** | 105.99 | **105.70** | 95.9 / 105.7 / 115.1 | +100.0 MW | +0.0 MW |
| **TAS1** | 89.15 | **87.33** | 78.1 / 87.9 / 94.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 96.20 | **93.44** | 81.4 / 93.8 / 104.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-11 04:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `768`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$259,470.03` vs AEMO Baseline `A$199,767.45` (**+59,702.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$253,538.35` vs AEMO Baseline `A$194,809.89` (**+58,728.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$6,330.01` vs AEMO Baseline `A$7,010.64` (**-680.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$232,854.34` (`295.8 MWh`) vs AEMO Baseline `A$204,697.01` (`526.0 MWh`) (**+28,157.32**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.76 | 11.30 | -4.0% |
| QLD1 | 12.14 | 10.19 | -16.1% |
| SA1 | 25.91 | 16.64 | -35.8% |
| TAS1 | 11.91 | 9.55 | -19.8% |
| VIC1 | 13.34 | 10.59 | -20.7% |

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
