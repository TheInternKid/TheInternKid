# Solar Vending Machine Admin App - UI/UX Plan (Based on Provided Screens)

## 1) UI Direction from Your Mockups

Base sa images mo, ang visual direction ay:
- **Theme**: eco/solar (green + white + soft gray background)
- **Style**: rounded cards, icon-driven menu, dashboard-first navigation
- **Audience**: admin/operator (mas importante ang readability kaysa decorative visuals)

Design goal: **mabilis basahin ang status + 1-tap critical actions** (example: power-off when low battery / bad weather).

---

## 2) Screen-by-Screen Plan

## A. Login Screen
### Goal
Secure and fast admin login.

### UI Blocks
1. App logo + title (`SOLAR VENDING MACHINE`) + subtitle (`Monitoring & Recording`)
2. Username + password fields
3. Remember me checkbox
4. Primary CTA button: `LOG IN`
5. Optional: `Forgot Password`

### UX Notes
- Keep only admin login methods enabled.
- Show clear error states (`Invalid credentials`, `No internet`, `Server unavailable`).
- Optional biometric login after first successful sign-in.

---

## B. Main Menu Screen
### Goal
Entry point for all modules.

### UI Blocks (same as your mockup)
- Dashboard
- Charging Monitor
- PET Bottle Monitoring
- AI Monitoring
- Reports / Logs
- Logout

### UX Notes
- Use large tap targets (minimum 48dp height).
- Add small right-arrow indicators for navigation clarity.
- Pin app version and machine/site label at footer.

---

## C. Dashboard Screen
### Goal
Quick health check of machine.

### Priority Cards (top to bottom)
1. **Battery Level** (percent + visual bar)
2. **Solar Status** (`Charging` / `Low Input` / `No Input`)
3. **Available Ports**
4. **PET Bottle Count**
5. **Machine Status** (`Online`, `Offline`, `Maintenance`)
6. **Critical Action Card**: `Power Off Machine` (red-accent confirmation flow)

### UX Notes
- Color coding:
  - Green: normal
  - Amber: warning
  - Red: critical
- Show `Last updated` timestamp to avoid confusion on stale data.

---

## D. Charging Monitor Screen
### Goal
Real-time charging operations visibility.

### UI Blocks
1. Active charging timer (global session clock)
2. Live electrical metrics (Voltage, Current, Watts)
3. Active/Recent charging sessions list
4. Per-session duration + estimated energy used

### UX Notes
- Add filter chips: `Active`, `Completed Today`, `All`.
- Add empty state when no active users: `No charging in progress`.

---

## E. PET Bottle Monitoring Screen
### Goal
Track bottle collection and reward-trigger metrics.

### UI Blocks
1. Daily / weekly bottle chart
2. Total bottles collected
3. Equivalent charging credits summary
4. Recent bottle drop events (timestamp + count)

### UX Notes
- Add date-range selector (`Today`, `7 days`, `30 days`).
- Use concise labels for readability while walking/field operation.

---

## F. AI Monitoring Screen
### Goal
Operational monitoring from Raspberry Pi camera detections.

### UI Blocks
1. Live status badge (`Recording`, `Idle`, `Disconnected`)
2. Detection timeline (`Person detected`, `Bottle detected`)
3. Quick actions:
   - Open recordings
   - Export incident clip

### UX Notes
- Do not autoplay heavy videos in list; use thumbnails first.
- Add confidence indicator for AI events if available.

---

## G. Reports / Logs Screen
### Goal
Admin analytics + audit trail.

### UI Blocks
1. KPI cards (Energy Generated, Energy Used, Bottles, Charging sessions)
2. Chart section (bar/line)
3. Daily logs list with details
4. Export actions (CSV/PDF)

### UX Notes
- Include filter row: date range, machine, event type.
- Sticky filter header for faster repeated analysis.

---

## H. Remote Power-Off Flow (Critical UX)
### Goal
Safe and intentional shutdown.

### Flow
1. Tap `Power Off Machine`
2. Confirmation modal #1 (`Are you sure?`)
3. Reason selection (`Low battery`, `Bad weather`, `Maintenance`, `Manual override`)
4. Confirmation modal #2 with countdown (3s)
5. Show command result (`Sent`, `Acknowledged`, `Failed`)

### Safety Rules in UI
- Disable button while command in progress.
- Show command ID and timestamp for traceability.
- Provide retry only when backend confirms failure.

---

## 3) Design System Plan

## Colors (from your mockups)
- Primary Green: `#2E6B3D` (approx)
- Surface Light: `#F5F7F2`
- Text Dark: `#1F2A22`
- Warning: `#E3A008`
- Critical: `#D64545`

## Typography
- Headings: medium-bold, high contrast
- Data numbers (battery %, timer): monospaced or semi-bold for clarity
- Minimum readable size: 14sp body, 16sp important labels

## Components to Build First
- `StatusCard`
- `MetricTile`
- `SectionHeader`
- `PrimaryActionButton`
- `DangerActionButton`
- `RealtimeBadge`
- `LogListItem`

---

## 4) Flutter Widget/Module Mapping

- `features/auth/presentation/pages/login_page.dart`
- `features/navigation/presentation/pages/main_menu_page.dart`
- `features/dashboard/presentation/pages/dashboard_page.dart`
- `features/charging_monitor/presentation/pages/charging_monitor_page.dart`
- `features/bottle_monitor/presentation/pages/bottle_monitor_page.dart`
- `features/ai_monitoring/presentation/pages/ai_monitoring_page.dart`
- `features/reports_logs/presentation/pages/reports_logs_page.dart`
- `features/machine_control/presentation/widgets/power_off_dialog.dart`

Shared widgets:
- `core/ui/widgets/status_card.dart`
- `core/ui/widgets/kpi_tile.dart`
- `core/ui/widgets/app_scaffold_shell.dart`

---

## 5) UI Performance Plan

- Use `ListView.builder` for logs/events/history lists.
- Use skeleton loaders instead of blocking spinners.
- Use paginated data in Reports/Logs and Media screens.
- Split providers per card/module so one stream update does not rebuild entire screen.
- Cache last-known dashboard values for quick initial paint.

---

## 6) Accessibility & Field Usability

- High color contrast for outdoor readability.
- Buttons and list rows must be glove-friendly tap size.
- Add offline banner (`Showing last synced data`) when no network.
- Use icon + text labels (not icon-only) for operator clarity.

---

## 7) Suggested UI Implementation Timeline (10 Working Days)

1. **Day 1**: Theme tokens + reusable components
2. **Day 2**: Login + Main Menu UI
3. **Day 3-4**: Dashboard UI + state wiring
4. **Day 5**: Charging Monitor UI
5. **Day 6**: PET Bottle Monitoring UI
6. **Day 7**: AI Monitoring + recording list UI
7. **Day 8**: Reports/Logs UI + filters
8. **Day 9**: Power-off flow (double confirmation UX)
9. **Day 10**: Polish, responsive checks, dark mode prep

---

## 8) Final UI Recommendation

For your app, prioritize these 3 UX principles:
1. **Status first** (battery, machine health, charging activity always visible quickly)
2. **Critical action safety** (power-off must be deliberate and auditable)
3. **Operator speed** (few taps, clear labels, readable outdoors)

If you want, next step puwede akong gumawa ng:
- low-fidelity wireframe breakdown per screen, and/or
- Flutter widget tree starter per page para coding-ready agad.
