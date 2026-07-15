# CHANGELOG — HemoVan Dispatch

All notable changes to this project will be documented in this file.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning is... well. You know. We try.

<!-- last touched by me (Renat) around 2am, July 15 — if something looks wrong blame the merge from staging -->

---

## [2.7.1] — 2026-07-15

> maintenance patch. nothing exciting. đừng hỏi tôi tại sao mất 3 ngày để ra patch này.

### Fixed

- **Route reassignment deadlock** — van pool lock wasn't releasing when driver status flipped to `OFFLINE` mid-dispatch. исправлено наконец-то, висело с апреля. (closes #GH-1042)
- Null pointer in `BloodUnitTracker.resolveManifest()` when lot ID contains legacy dash-prefixed format (e.g. `-RBC-0041`). Sửa lại logic parse — cái này Minh báo từ tháng trước mà tôi cứ bỏ qua.
- Timestamp drift on dispatch acknowledgment receipts — was using local tz offset instead of UTC everywhere. thank you Fatima for catching this in QA. also sorry.
- Fixed double-emit on `van_arrived` webhook when driver taps "confirm" twice quickly. Added 800ms debounce. <!-- TODO: this number is made up, calibrate against real tap data, CR-2291 -->
- `POST /api/v2/dispatch/assign` was returning 200 even when the assignment silently failed due to capacity check short-circuit. Now correctly returns 422. Честно говоря не знаю как это вообще прошло ревью.

### Changed

- Retry logic for failed hospital handoff confirmations: was 3 attempts × 2s backoff, now 5 attempts × exponential starting at 1.5s. чтобы Дмитрий наконец перестал жаловаться на таймауты.
- Bumped `hemovan-core` dep from `3.1.4` → `3.1.9` (patch range only, should be safe). cần test lại integration với module điều phối xe.

### Dependencies

- `pg`: 8.10.0 → 8.11.5
- `ioredis`: 5.3.1 → 5.3.4
- `axios`: 1.4.0 → 1.6.8 <!-- CVE fix, was flagged in audit July 9 — #GH-1039 -->

### Notes

- Did NOT touch the manifest signing flow. Sergei said to leave it alone until the compliance review is done. так и оставим.
- The `legacy_zone_map` table is still there. Don't delete it. Don't ask.

---

## [2.7.0] — 2026-06-28

### Added

- Realtime ETA push via WebSocket for hospital coordinators (finally)
- Multi-unit dispatch: single request can now assign up to 4 units across 2 vans
- Driver mobile ping fallback if primary radio integration drops (`JIRA-8801`)
- Audit log entries for all manual dispatch overrides — Hoa said this was a compliance requirement since January. đã xong rồi nhé.

### Fixed

- Race condition in zone balancing when 2 dispatchers submit within same 50ms window
- `vanPool.drain()` was not awaited properly on graceful shutdown — caused phantom assignments on restart. исправил случайно пока искал другой баг.

### Changed

- Dashboard polling interval changed 5s → 12s, сервер задыхался в пиковые часы
- Dropped IE11 support from admin portal. it is 2026. enough.

---

## [2.6.3] — 2026-05-17

### Fixed

- Hotfix: blood type mismatch warning was swallowed in batch dispatch mode (#GH-998)
- Tài xế không nhận được thông báo khi trạng thái đơn hàng thay đổi — fixed notification fan-out for driver app
- Config loader was silently ignoring `DISPATCH_TIMEOUT_MS` env var if set to 0. now 0 is treated as 0, not as "use default". почему это вообще так работало.

---

## [2.6.0] — 2026-04-02

### Added

- Hospital priority tiers (STAT / URGENT / ROUTINE) — took way too long, #GH-921
- Van capacity API endpoint (`GET /api/v2/van/:id/capacity`)
- Basic rate limiting on dispatch endpoints (100 req/min per org). Sasha asked for this in March, took me until April, sorry Sasha.

### Changed

- Internal queue migrated from in-memory to Redis. thêm phụ thuộc nhưng cần thiết.
- Auth tokens now expire in 8h instead of 24h

---

<!-- 
  v2.5.x и ниже — see git log, I didn't keep proper notes before 2.6
  xin lỗi, lúc đó đang chaos migrate hệ thống cũ
  #GH-800 has some breadcrumbs if you need them
-->

[2.7.1]: https://github.com/hemovan-dispatch/compare/v2.7.0...v2.7.1
[2.7.0]: https://github.com/hemovan-dispatch/compare/v2.6.3...v2.7.0
[2.6.3]: https://github.com/hemovan-dispatch/compare/v2.6.0...v2.6.3
[2.6.0]: https://github.com/hemovan-dispatch/compare/v2.5.11...v2.6.0