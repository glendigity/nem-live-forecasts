# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T00:45:00+11:00`
- **Published (Sydney):** `2026-12-15T00:37:10.007102+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `8a05d4db7856a8538448f07c2524ee8b6face695c5435db5c3cc0766ce77078d`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-0045.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 141.60 | **136.82** | 127.9 / 137.1 / 145.2 | +0.0 MW | +100.0 MW |
| **QLD1** | 113.07 | **117.04** | 110.4 / 116.8 / 124.4 | +0.0 MW | +0.0 MW |
| **SA1** | 120.44 | **124.48** | 116.0 / 123.9 / 134.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 108.87 | **108.45** | 102.5 / 108.5 / 114.2 | +100.0 MW | +0.0 MW |
| **VIC1** | 122.61 | **122.56** | 114.7 / 122.5 / 130.3 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1845` (`v3`: 825 · `v4`: 1020)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$624,673.95` vs AEMO Baseline `A$448,205.99` (**+176,467.95**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$610,651.13` vs AEMO Baseline `A$434,108.37` (**+176,542.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$21,587.66` vs AEMO Baseline `A$23,421.00` (**-1,833.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$644,854.46` (`614.7 MWh`) vs AEMO Baseline `A$482,305.88` (`730.1 MWh`) (**+162,548.58**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.46 | 11.93 | -31.7% |
| QLD1 | 14.60 | 10.74 | -26.4% |
| SA1 | 26.62 | 18.79 | -29.4% |
| TAS1 | 14.58 | 11.84 | -18.8% |
| VIC1 | 16.71 | 13.13 | -21.5% |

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
