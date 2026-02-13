# Solar Vending Machine Admin App Plan (Flutter + Dart + Firebase)

## 1) Recommended State Management (Opinion)

For your app requirements (real-time machine data, admin-only controls, logs, videos, and remote power-off), the best balance of **speed + scalability + clean code** is:

- **Riverpod (recommended primary choice)**
  - Fast rebuild control (`select`, granular providers)
  - Test-friendly and decoupled from UI
  - Works very well with Clean Architecture layers
  - Easy handling of streams from Firestore/Realtime DB

- **StateNotifier / AsyncNotifier (inside Riverpod)**
  - Use `AsyncNotifier` for async states (loading/error/data)
  - Use `StreamProvider` for live dashboards (battery, charging sessions, machine status)

### Why not only BLoC for this?
BLoC is solid for enterprise, but for this project Riverpod gives faster development and less boilerplate while still staying scalable.

### Suggested hybrid
- **Riverpod** for app state
- **Freezed + sealed states** for immutable models and predictable UI state transitions
- **GoRouter** for role-based navigation guards (admin-only)

---

## 2) Clean Architecture Structure

```text
lib/
  core/
    constants/
    error/
    network/
    utils/
    services/        # logger, connectivity, secure storage wrappers
  features/
    auth/
      data/
        datasources/
        models/
        repositories/
      domain/
        entities/
        repositories/
        usecases/
      presentation/
        providers/
        pages/
        widgets/
    dashboard/
    charging_monitor/
    bottle_monitor/
    ai_monitoring/
    reports_logs/
    machine_control/
```

### Layer responsibilities
- **Presentation**: UI, Riverpod providers/controllers, view states
- **Domain**: Pure business logic (entities + use cases), no Firebase imports
- **Data**: Firebase implementation, DTO mapping, repository impl

---

## 3) Firebase Services Mapping

- **Firebase Auth**
  - Admin login only
  - Optional MFA for high-risk command screens (power-off)

- **Cloud Firestore**
  - Dashboard aggregates
  - Charging sessions metadata
  - Logs / audit trail
  - Alerts and machine status

- **Firebase Realtime Database**
  - Very fast live telemetry (battery %, voltage, current, charging in-progress)

- **Cloud Storage**
  - Recorded video clips from Raspberry Pi camera
  - Thumbnails for quick list loading

- **Cloud Functions**
  - Secure command bridge for `power_off`
  - Validate admin role and machine state before sending command

- **Firebase Cloud Messaging**
  - Push alerts (low battery, machine offline, intrusion/person detected)

---

## 4) Core Feature Plan (MVP to v1)

### Phase 1: Foundation
1. Flutter project bootstrap (flavors: dev/staging/prod)
2. Firebase setup per flavor
3. Clean Architecture folder scaffolding
4. Riverpod + GoRouter + Freezed setup
5. Auth module (admin sign-in, session handling)

### Phase 2: Real-time Monitoring
1. Dashboard (battery, status, active charging count)
2. Charging Monitor (who is charging, duration, power used)
3. PET Bottle Monitoring (counts, recent activity)
4. AI Monitoring feed metadata (detections + timestamps)

### Phase 3: Records & Media
1. Reports/Logs list + filters (date range, machine, event type)
2. Video list from Storage with preview thumbnail
3. Video detail view (stream/download link)

### Phase 4: Remote Control & Safety
1. Power-off command screen (admin confirmation + reason)
2. Cloud Function command endpoint
3. Command acknowledgment + retry/failure handling
4. Complete audit logging (`who`, `when`, `why`, `result`)

### Phase 5: Hardening
1. Offline caching for last known status
2. Role-based access checks in app + backend
3. App performance tuning and crash monitoring
4. UAT and release checklist

---

## 5) Data Model (High-level)

- `machines/{machineId}`
  - status, batteryLevel, solarInputW, availablePorts, updatedAt
- `machines/{machineId}/telemetry/{timestamp}`
  - voltage, current, chargingUsersCount, temperature
- `chargingSessions/{sessionId}`
  - userLabel, startAt, endAt, durationSec, energyWh, machineId
- `bottleEvents/{eventId}`
  - machineId, bottleCountIncrement, detectedAt
- `aiEvents/{eventId}`
  - machineId, type(person/bottle), confidence, mediaPath, detectedAt
- `commands/{commandId}`
  - machineId, type(power_off), requestedBy, reason, status, executedAt
- `auditLogs/{logId}`
  - actorUid, action, targetId, metadata, createdAt

---

## 6) Security Rules & Command Safety

- Admin-only read/write using custom claims (`role=admin`)
- `power_off` can only be requested by admins
- Rate-limit or cooldown for shutdown command
- Require confirmation flow in app (double confirm)
- Every remote command must create immutable audit log

---

## 7) Performance Guidelines

- Use stream-based widgets only where needed (avoid full-screen stream rebuild)
- Use pagination for logs/videos
- Use thumbnails + lazy loading for media
- Cache static metadata locally (Hive/Isar/shared prefs wrapper)
- Use background isolates for heavy JSON parsing if needed

---

## 8) Suggested Package Set

- State: `flutter_riverpod`, `riverpod_annotation`
- Models: `freezed`, `json_serializable`
- Routing: `go_router`
- Firebase: `firebase_core`, `firebase_auth`, `cloud_firestore`, `firebase_database`, `firebase_storage`, `cloud_functions`, `firebase_messaging`
- Utils: `dio`, `logger`, `intl`, `equatable`

---

## 9) 2-Week Execution Plan (Sample)

### Week 1
- Day 1-2: Project setup, CI, flavors, Firebase wiring
- Day 3-4: Auth + role guard + base dashboard cards
- Day 5-7: Live telemetry streams + charging monitor list

### Week 2
- Day 8-9: Bottle monitoring + AI event list
- Day 10-11: Reports/logs filters + pagination
- Day 12-13: Power-off command flow + audit logs
- Day 14: QA, performance checks, release candidate

---

## 10) Final Recommendation

If your priority is **faster dev + optimized runtime + maintainable architecture**, go with:

- **Clean Architecture + Riverpod + Firebase (Firestore + RTDB hybrid)**
- Keep critical controls (like machine shutdown) behind **Cloud Functions + strict role checks + audit trail**
- Build in phases, shipping the real-time dashboard first, then controls and media

This setup is strong for your admin-focused solar vending monitoring app and scalable for multiple machines in the future.
