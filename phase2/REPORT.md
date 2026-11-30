# USTEC PHASE II - DATA RECEIPT & DIGEST

Run: phase2_digest.py (python 3.12.14) at 2026-11-30 08:28:01 UTC. Input dir: `/workspace/USTEC`. Files found: 2.

## MANIFEST

| file | bytes | md5 | rows | first bar | last bar | tf | claimed | actual | symbol |
|---|---|---|---|---|---|---|---|---|---|
| CCMonthCapture USTEC D1 20210101-20261130.csv | 13811 | cb60d258bb006516cd522b5e5c2679b2 | 237 | 2026-01-01 22:00:00 | 2026-11-29 22:00:00 | d1 | 2021-2026 | 2026-01-01 22:00:00 .. 2026-11-29 22:00:00 | USTEC(NAS) |
| CCMonthCapture USTEC t750 20210101-20261130.csv | 18305490 | ca3ed8b2764f3d170343fa85e28d2cb8 | 327218 | 2021-01-03 23:01:23 | 2026-11-30 07:58:45 | t750 | 2021-2026 | 2021-01-03 23:01:23 .. 2026-11-30 07:58:45 | USTEC(NAS) |

- **d1**: 237 rows (1 file), 2026-01-01 22:00:00 .. 2026-11-29 22:00:00; overlap 0/0 identical, 0 conflicts.
- **t750**: 327218 rows (1 file), 2021-01-03 23:01:23 .. 2026-11-30 07:58:45; overlap 0/0 identical, 0 conflicts.
- **UNDER-DELIVERY vs filename**: CCMonthCapture USTEC D1 20210101-20261130.csv claims 2021-2026 but actual coverage starts 2026-01-01 (head missing 5+ years).

## FORMAT

- CCMonthCapture USTEC D1 20210101-20261130.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture USTEC t750 20210101-20261130.csv: 7 fields date,time,O,H,L,C,V confirmed

## INTEGRITY

- **d1**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 0; zero-volume 0.
- **t750**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 0; zero-volume 0.

## GAPS & SEAMS

Timezone evidence (finest timeframe t750): UTC: session-open days (first bar after a >6h gap) start at 21:00-23:59 in 99% of cases; the 21/22 split flips with US DST (EDT/EST), matching the 21:00/22:00 UTC session boundary (histogram in receipt.json).
- d1 (thr 60.0h): weekend 48, holiday 0, UNEXPLAINED 0.
- t750 (thr 6.0h): weekend 308, holiday 5, UNEXPLAINED 1.
  - UNEXPLAINED 2025-11-28 02:29:07 -> 2025-11-28 14:01:42 (11.5h)
- holiday gaps by name: Christmas x2; New Year's Day x2; National Day of Mourning (Carter) x1
- hole map **d1**: 45 zero-bar days (incl. 45 Fridays - this timeframe has no Friday bars in part of its range): 2026-01-02, 2026-01-09 ... (full map in receipt.json)
- hole map **t750**: 6 zero-bar days: 2022-12-25, 2023-01-01 ... (full map in receipt.json)
- weekend seams: 303 total across timeframes, mean |drift| 0.00%, worst 5:
  - [t750] 2023-10-13 20:29:13 -> 2023-10-15 22:00:15 close 14984.80000 reopen 15004.60000 drift +19.80000 (0.13%)
  - [t750] 2023-03-10 21:57:37 -> 2023-03-12 22:05:55 close 11874.20000 reopen 11868.20000 drift -6.00000 (-0.05%)
  - [t750] 2026-08-21 20:55:32 -> 2026-08-23 22:02:26 close 29263.00000 reopen 29255.10000 drift -7.90000 (-0.03%)
  - [t750] 2022-02-25 21:53:26 -> 2022-02-27 23:03:29 close 13723.90000 reopen 13720.70000 drift -3.20000 (-0.02%)
  - [t750] 2022-07-22 20:26:42 -> 2022-07-24 22:00:25 close 12400.80000 reopen 12398.80000 drift -2.00000 (-0.02%)

## BAD TICKS

- **d1**: 80 flagged bars (delta_close x63; wick x57). Full rows in anomalies.csv.
- **t750**: 30 flagged bars (delta_close x27; wick x15; H x2). Full rows in anomalies.csv.

## CROSS-VALIDATION

- same-timeframe overlaps: no same-timeframe overlaps (one file per timeframe)
- daily H/L t750 vs d1, printed-day: 237 days, H match 5 (2.1%), L match 13 (5.5%)
- daily H/L t750 vs d1, session-day: 237 days, H match 204 (86.1%), L match 212 (89.5%)

## CALIBRATION DIGEST

(per-year tables shown for 2021+; full history incl. pre-2021 in receipt.json. Cost tiers for USTEC: base 1.0000, stress 2.0000 per unit = 1.00000/2.00000 pips, as % of avg bar range.)

### d1 (reference bars/day ~n/a; ref ticks/day ~n/a (no tick file this run))

- d1: cross-validation/synthetic frame; per-year table and 2021+ stats in receipt.json.

### t750 (reference bars/day ~n/a; ref ticks/day ~n/a (no tick file this run))

- t750: cross-validation/synthetic frame; per-year table and 2021+ stats in receipt.json.


## PHASE II READINESS

- t500 ABSENT: MA layer not runnable; t500 exports required.
- t100 entry layer ABSENT - faithful-transpose cells not yet runnable offline; t100 exports still required. t300/t750 cells are not derivable from t500 alone.
- not present in this run: t300, t500. t300 would be derivable from t100 (groups of 3, phase calibrated by sweep) if t100 present; t750 from t1 ticks (groups of 750) where tick coverage exists; neither is derivable from a coarser bar file alone.
- present extra timeframes enabling cross-validation: t750, d1. NOT present in this run: t300.
- No strategy backtest in this run - receipt and digest only; the strategy grid is a separate, later prompt.

## METHOD

- Tool: `phase2_digest.py` (python 3.12.14, stdlib only): `python3 phase2_digest.py <input_dir> [--instrument I --spread-base B --spread-stress S --pip P --synth-t500] [--out DIR]`; artifacts written next to the data; raw files read-only (in-memory copies).
- Parse: CSV, delimiter/header auto-detected; dates YYYY.MM.DD/YYYY-MM-DD/YYYY/MM/DD/YYYYMMDD; times HH:MM[:SS[.fff]]; bar files = 7 fields date,time,O,H,L,C,V (time,date auto-swapped); tick files = 4 fields date,time,bid,ask (ms timestamps) summarized as tick reference only. Bar timestamps are OPEN times, printed as-is; close-time = next bar open; last bar of each file open-ended.
- Symbol gate per file: median price outside the USTEC range (>=200) => SUSPECT wrong symbol, excluded from merge, both readings reported. Refs: XAUUSD ~1798->~4500s; GBPJPY ~124-220; EURUSD ~0.8-1.6.
- Merge per timeframe: dedupe by timestamp across files; overlaps compared bit-for-bit on printed OHLCV; conflicts reported with both readings (first file kept for stats, count disclosed). Integrity: field count != 7; H < max(O,C) or L > min(O,C); duplicate/non-monotonic timestamps; zero-range; zero-volume.
- Gap threshold per timeframe = max(6h, 2.5x median inter-bar gap). Class: weekend = Thu/Fri/Sat -> Sun/Mon 40-80h (intraday DST-adjusted 48-50h: 49h + Sun-Fri UTC offset, 4h EDT / 5h EST); holiday = span covers a computed US federal holiday 1998-2026 (Good Friday via computus, observance shifts, + 2025-01-09); else UNEXPLAINED (each listed). Hole map: zero-bar dates in [first,last] excl. Saturdays + listed holidays.
- Bad ticks (instrument-scaled, % of price): |dClose| > 1.5% of prev close (across_gap if gap > threshold), wick (H-L) > 2.5% of close, H or C == next session's reopen open (3dp) after such a gap (feed-contamination class). All flagged -> anomalies.csv; nothing deleted or fixed.
- Cross-validation: same-timeframe overlap equality; t500 = groups of 5 consecutive t100 (all 5 phases swept from file start, exact OHLCV + span); t300 = groups of 3; t100/t750 vs groups of 100/750 t1 ticks (mid and bid); daily H/L of finest frame vs h4/d1 under BOTH day definitions: printed date and DST-aware session day (open 22:00 UTC EDT / 23:00 UTC EST); --synth-t500 builds t500 from t100 groups of 5 phase 0, marked SYNTHETIC (on XAUUSD native t500 matched phase 3, 375380/375380 exact, so synthetic phase-0 grid is not bit-identical to the native chart).
- Digest: per-year bars/day, implied ticks/day = bars/day x tick size, median min/bar, avg/median range and % of close; cost ratio = spread / avg range (base 1.0, stress 2.0 per unit = 1.0/2.0 pips); hourly density on printed hours; Feb-Mar 2026 blowoff/crash metrics; weekend seam drift = reopen - prior close. Timezone: session-open first-bar hour histogram of finest timeframe vs the 21:00/22:00 UTC boundary (DST-shifting).
- Budget: REPORT.md hard-capped at 15 KB (long lists truncated here; full detail in receipt.json / anomalies.csv). Prices 2dp, percentages 2dp, timestamps full date+time as printed.
