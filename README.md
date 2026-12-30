# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T02:10:00+11:00`
- **Published (Sydney):** `2026-12-31T02:02:54.658872+11:00` (**`+126s`** before interval start)
- **SHA-256 Digest:** `d48174fce49edc1edbd3004c414668aa9e25a3450ce4b0a5bbeb0b8accfa9b54`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-0210.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 124.34 | **114.06** | 104.2 / 114.2 / 123.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 106.46 | **105.03** | 97.2 / 104.9 / 113.3 | +0.0 MW | +0.0 MW |
| **SA1** | 120.27 | **115.53** | 102.7 / 115.5 / 128.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 113.07 | **104.14** | 93.1 / 104.9 / 112.5 | +100.0 MW | +0.0 MW |
| **VIC1** | 120.87 | **111.99** | 100.9 / 112.0 / 122.9 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5948` (`v3`: 825 · `v4`: 1516 · `v5`: 3607)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,386,058.48` vs AEMO Baseline `A$1,968,864.08` (**+417,194.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,341,695.78` vs AEMO Baseline `A$1,927,509.65` (**+414,186.12**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$59,846.54` vs AEMO Baseline `A$68,600.34` (**-8,753.80**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,086.45` (`464.2 MWh`) vs AEMO Baseline `A$2,007,089.21` (`583.9 MWh`) (**+390,997.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.09 | 9.30 | -23.1% |
| QLD1 | 11.04 | 8.20 | -25.8% |
| SA1 | 26.94 | 21.78 | -19.2% |
| TAS1 | 19.90 | 13.65 | -31.4% |
| VIC1 | 23.27 | 16.71 | -28.2% |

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
