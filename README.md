# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T13:00:00+11:00`
- **Published (Sydney):** `2027-01-02T12:52:55.567603+11:00` (**`+125s`** before interval start)
- **SHA-256 Digest:** `f3161a50099c7de161f7a77d096c606017e0fc42766e3d6c768be1ad3e50113f`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-1300.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -5.17 | **-1.63** | -6.9 / -2.0 / 4.7 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.55 | **-7.97** | -12.5 / -7.9 / -3.9 | +0.0 MW | +0.0 MW |
| **SA1** | -130.00 | **-115.74** | -168.0 / -113.0 / -69.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.96 | **-20.19** | -40.1 / -18.8 / -3.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -45.00 | **-33.87** | -46.5 / -34.6 / -19.3 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6588` (`v3`: 825 · `v4`: 1516 · `v5`: 4247)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,618,322.37` vs AEMO Baseline `A$2,140,304.07` (**+478,018.30**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,569,127.94` vs AEMO Baseline `A$2,094,850.19` (**+474,277.75**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,187.64` vs AEMO Baseline `A$74,630.14` (**-9,442.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,634,315.58` (`589.4 MWh`) vs AEMO Baseline `A$2,169,480.34` (`476.4 MWh`) (**+464,835.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.56 | 8.94 | -22.7% |
| QLD1 | 10.55 | 7.87 | -25.5% |
| SA1 | 26.03 | 21.07 | -19.0% |
| TAS1 | 18.94 | 13.25 | -30.1% |
| VIC1 | 22.01 | 15.67 | -28.8% |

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
