# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T08:20:00+11:00`
- **Published (Sydney):** `2027-01-02T08:12:50.307892+11:00` (**`+130s`** before interval start)
- **SHA-256 Digest:** `9bee90326363805b50c2ebdb17b4917b62fbd94b5961fabc060207debd7bb130`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-0820.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -6.21 | **-1.67** | -6.7 / -2.3 / 5.5 | +0.0 MW | +0.0 MW |
| **QLD1** | -5.25 | **-6.21** | -10.1 / -6.2 / -2.5 | +0.0 MW | +0.0 MW |
| **SA1** | -94.00 | **-78.75** | -104.1 / -80.6 / -47.3 | -100.0 MW | -100.0 MW |
| **TAS1** | 1.17 | **-0.30** | -15.2 / -0.6 / 15.9 | -100.0 MW | +100.0 MW |
| **VIC1** | -8.01 | **-8.65** | -16.2 / -8.8 / -0.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6544` (`v3`: 825 · `v4`: 1516 · `v5`: 4203)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,597,340.35` vs AEMO Baseline `A$2,125,017.56` (**+472,322.78**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,548,513.83` vs AEMO Baseline `A$2,079,830.90` (**+468,682.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,942.35` vs AEMO Baseline `A$74,426.45` (**-9,484.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,613,456.18` (`250.2 MWh`) vs AEMO Baseline `A$2,154,257.35` (`302.0 MWh`) (**+459,198.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.62 | 8.97 | -22.8% |
| QLD1 | 10.62 | 7.91 | -25.5% |
| SA1 | 26.09 | 21.09 | -19.2% |
| TAS1 | 19.01 | 13.29 | -30.1% |
| VIC1 | 22.12 | 15.76 | -28.8% |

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
