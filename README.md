# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-06T22:05:00+11:00`
- **Published (Sydney):** `2026-12-06T21:57:09.983285+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `1f9a780b29bcb303df3850b77202a80bee81584d7f287745968bd80383efd053`
- **DigiCert Timestamp Proof:** `receipts/20261206/seal-20261206-2205.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 150.10 | **149.93** | 135.3 / 150.0 / 164.5 | +100.0 MW | +6.3 MW |
| **QLD1** | 126.90 | **139.64** | 125.5 / 139.9 / 153.3 | +100.0 MW | +0.0 MW |
| **SA1** | 136.04 | **102.15** | 71.8 / 98.4 / 143.3 | +100.0 MW | +100.0 MW |
| **TAS1** | 199.84 | **134.94** | 76.4 / 136.1 / 191.3 | +100.0 MW | +100.0 MW |
| **VIC1** | 216.98 | **149.19** | 92.0 / 149.9 / 204.5 | +100.0 MW | +100.0 MW |

---

_Awaiting first settled pre-outcome intervals._

---

## Independent Verification

Every 5-minute JSON receipt in `receipts/` is paired with a signed DigiCert RFC-3161 `.tsr` proof. Verify any interval offline:
```bash
openssl ts -reply -in receipts/YYYYMMDD/seal-YYYYMMDD-HHMM.tsr -text | grep -E 'Time stamp|Message data'
```

## Methodology & Shadow-Mode Pilots

- **Public data only:** Uses strictly pre-gate-closure NEMWEB public feeds (`DispatchIS`, `DispatchSCADA`, `P5MIN`, `PredispatchIS`; unit-confidential constraint rows excluded).
- **Apples-to-apples benchmark:** Both strategies control an identical `100 MW / 200 MWh` battery (85% round-trip efficiency, `A$10/MWh` discharge wear, `A$1/MWh` slippage) with zero manual overrides.
- **Automated settlement:** Settled every 30 minutes against official `DispatchIS` actuals. Only strictly pre-outcome intervals count toward the scorecard.
- **30-day shadow-mode pilots:** Interested in benchmarking this engine against your incumbent autobidder on your own BESS or VPP asset specs? Open an issue or reach out directly.
