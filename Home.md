# Home (CEO Dashboard)

The **Dashboard** is the app's landing page after login for admin accounts — a single-screen rollup of client health, task load, and content-calendar throughput. It's **admin-only**; a team-member account never sees the sidebar link and is bounced to `/clients` if they hit the URL directly.

- **Route:** `/dashboard`
- **Sidebar entry:** "Dashboard" (icon: `dashboard`), first item in the nav
- **Access:** admin only, enforced by `RequireAdmin` (`client/src/components/auth/RequireAdmin.jsx`) — a team-member `user` object with `role !== "admin"` gets `router.replace("/clients")` before the page ever renders
- **Page file:** `client/src/app/dashboard/page.js`

---

## 1. Layout

\`\`\`
DashboardPage (page.js)
├── header bar (search, notifications, help, Support link, user avatar)
└── DashboardShell
    ├── MetricsGrid          (5 KPI cards, full width)
    ├── TeamWorkload         (left, 7/12 columns on desktop)
    ├── TasksDueToday        (right, 5/12 columns on desktop)
    └── ClientHealthScore    (full width, table)
\`\`\`

All four widgets share one combined `loading` flag — the dashboard is considered "loading" as long as **any** of its five underlying data fetches (clients, tasks, team members, agreements, content-calendar entries) is still in flight, and flips to loaded the instant the last one settles. Each widget shows its own skeleton/pulse placeholder while `loading` is true.

## 2. Data Sources

`DashboardShell` (`client/src/components/dashboard/DashboardShell.js`) fires five fetches on mount, each into its own Redux slice, and derives everything else client-side with `useMemo`:

| Fetch | Slice | Used for |
|---|---|---|
| `fetchClients({ limit: 500 })` | `state.clients` | Total Clients, new-this-month count, upcoming renewals, Client Health Score table |
| `fetchTasks({ limit: 500 })` | `state.tasks` | Open Tasks, due-today count, Team Workload, Tasks Due Today list |
| `fetchTeamMembers()` | `state.team` | Team Workload names/avatars |
| `fetchAgreements()` | `state.documents` | Pending Agreements count (`status === "pending_signature"`) |
| `fetchContentCalendarEntries({})` | `state.contentCalendar` | Posted This Month / pending count |

There is no dedicated `/api/dashboard` endpoint — everything is computed in the browser from data these five existing endpoints already return, capped at 500 rows each. That cap is a real ceiling to be aware of: once client or task counts exceed 500, dashboard totals will start silently under-counting rather than paginating further.

## 3. The Five KPI Cards (`MetricsGrid`)

| Card | Value | Subtitle |
|---|---|---|
| **Total Clients** | `clients.length` | `+N this month` (clients whose `createdAt` falls in the current calendar month) or "No new clients this month" |
| **Open Tasks** | count of tasks with `status !== "completed"` | `N due today` or "None due today" |
| **Posted This Month** | content-calendar entries this month with `status === "posted"` | `N pending` (the rest of this month's entries) |
| **Upcoming Renewals** | clients with `renewal` between now and +30 days | `Next: <client name>` (soonest renewal) or "None in next 30 days" |
| **Pending Agreements** | agreements with `status === "pending_signature"` | "Awaiting signature" or "All signed" |

Subtitle color is driven by a `changeType` of `positive` (emerald), `negative` (amber), or `neutral` (gray) — e.g. tasks due today and pending agreements are colored as "negative" attention-grabbers even though they're not literally bad, they're just "needs action."

## 4. Team Workload

Ranks up to the **top 6** team members by open-task count (tasks with `status !== "completed"` whose `assignees` array includes that member's id), each with a progress bar scaled relative to whoever has the most open tasks (`widthPercent = taskCount / maxCount * 100`). Bar color escalates with load:

- `< 40%` of max → light bar (`bg-primary/50`)
- `40–79%` → solid primary color
- `≥ 80%` → red (overloaded)

Links out to `/team`.

## 5. Tasks Due Today / Upcoming Tasks

This widget's heading is dynamic, not fixed:

- If there's at least one open task due **today**, it shows **"Tasks Due Today"** with up to 6 of them (soonest first), and the pill shows the *total* count due today (even if more than 6 exist).
- If nothing is due today, it falls back to **"Upcoming Tasks"** — the next 6 open tasks with a future due date — and the pill shows the total count of *all* open tasks (not just upcoming ones).

Each row has a checkbox that toggles the task straight to `completed` (or back to `todo`) directly from the dashboard via an optimistic update: the UI flips immediately (`setTaskStatusLocal`), then persists with `updateTask`, and rolls back to the previous status if the request fails. Links out to `/tasks`.

## 6. Client Health Score

A sortable table of **up to 10 clients**, sort options: Risk Level (lowest health score first, clients with no score sink to the bottom), Renewal Date (soonest first, no-renewal clients sink to the bottom), or Name (A→Z). Each row shows the client's services, renewal date, and a health badge:

| `clientHealth` | Badge |
|---|---|
| `null`/`undefined` | **Not Scored** (gray) |
| `80–100` | **Excellent** (green) |
| `60–79` | **Good** (green) |
| `40–59` | **Needs Attn** (amber) |
| `0–39` | **At Risk** (red) |

Clicking a row's chevron links to that client's detail page (`/clients/:id`).

## 7. Header Bar

Rendered directly in `page.js`, not part of `DashboardShell`: a mobile menu toggle, a search input (`SearchBar`), notification/help icon buttons, a "Support" link, and a hardcoded placeholder user avatar image. **The search bar is currently decorative** — `page.js` renders `<SearchBar />` with no `value`/`onChange` props, so typing into it does nothing yet; likewise the notification, help, and Support buttons have no handlers wired up.

---

## 8. Known Limitations

- **Search bar is a no-op.** It renders and accepts input but isn't connected to any search logic — a future "search across Agency OS" feature would need to actually wire this up.
- **Notification/help bell icons and the Support button are unwired** — pure UI at the moment.
- **500-row fetch cap** on clients and tasks means dashboard totals will be inaccurate (undercounting) once either list grows past 500 records — there's no pagination or server-side aggregation for the dashboard's numbers.
- **No dedicated dashboard API** — every metric is recomputed client-side from full-ish list fetches on every page load, which is wasteful compared to a purpose-built `/api/dashboard/summary` endpoint doing the aggregation in SQL, though fine at current data volumes.
- **Hardcoded avatar image** in the header (an Unsplash stock photo URL) rather than the logged-in admin's actual profile picture.
