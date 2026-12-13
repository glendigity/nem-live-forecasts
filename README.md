# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T03:05:00+11:00`
- **Published (Sydney):** `2026-12-14T02:57:17.533499+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `3e51068a5ada8e899e68c7b37b77661fe73da38c3c717023d41807f9af23f241`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0305.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 143.72 | **141.94** | 131.9 / 141.9 / 152.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 114.77 | **119.88** | 112.2 / 119.7 / 128.1 | +0.0 MW | +0.0 MW |
| **SA1** | 122.44 | **128.10** | 117.5 / 127.5 / 140.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 107.67 | **107.28** | 100.6 / 107.3 / 113.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 120.37 | **119.83** | 111.4 / 120.1 / 127.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1593` (`v3`: 825 · `v4`: 768)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$614,001.59` vs AEMO Baseline `A$487,068.56` (**+126,933.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$601,537.52` vs AEMO Baseline `A$474,929.56` (**+126,607.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,504.84` vs AEMO Baseline `A$19,286.67` (**-1,781.83**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$590,527.41` (`246.5 MWh`) vs AEMO Baseline `A$461,251.30` (`209.0 MWh`) (**+129,276.12**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.09 | 11.26 | -20.1% |
| QLD1 | 14.50 | 10.82 | -25.4% |
| SA1 | 28.02 | 19.55 | -30.2% |
| TAS1 | 14.10 | 12.12 | -14.0% |
| VIC1 | 17.64 | 13.82 | -21.7% |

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
