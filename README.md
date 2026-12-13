# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T11:45:00+11:00`
- **Published (Sydney):** `2026-12-13T11:37:13.874327+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `2f27506eee80a37e0b47fc19ffa28edf003774848202e08b655afdcb7a5c0b80`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1145.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 95.49 | **93.28** | 80.7 / 94.0 / 104.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 80.73 | **82.59** | 73.6 / 82.3 / 93.1 | +0.0 MW | +0.0 MW |
| **SA1** | 103.00 | **113.19** | 87.5 / 111.8 / 143.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 100.18 | **99.08** | 91.0 / 99.3 / 106.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 102.88 | **103.90** | 91.4 / 103.7 / 117.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1415` (`v3`: 825 · `v4`: 590)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$580,252.32` vs AEMO Baseline `A$468,778.50` (**+111,473.82**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$569,455.23` vs AEMO Baseline `A$458,446.04` (**+111,009.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$15,512.88` vs AEMO Baseline `A$16,958.34` (**-1,445.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$536,807.67` (`69.1 MWh`) vs AEMO Baseline `A$424,382.81` (`38.4 MWh`) (**+112,424.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.80 | 11.35 | -17.8% |
| QLD1 | 14.55 | 10.94 | -24.8% |
| SA1 | 27.57 | 19.78 | -28.2% |
| TAS1 | 14.03 | 12.06 | -14.1% |
| VIC1 | 17.76 | 14.06 | -20.8% |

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
