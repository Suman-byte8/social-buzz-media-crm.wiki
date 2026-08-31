# Clients

The **Clients** area is two pages: a searchable/filterable list (`/clients`) and a per-client workspace with 12 tabs (`/clients/:id`). This is the core of the CRM — nearly every other feature (Invoices, Agreements, Content Calendar, Meeting Notes) is scoped to a client record.

- **List route:** `/clients`
- **Detail route:** `/clients/:id`
- **Sidebar entry:** "Clients" (icon: `group`)
- **Access:** any authenticated user (not admin-gated) — though individual detail-page **tabs** can be admin-only (see §3)

---

## 1. Clients List Page

**File:** `client/src/app/clients/page.js`

### Layout

\`\`\`
ClientsPage
├── header bar (search box, notifications/help icons, Support link) — this page's own, not shared
├── ClientsToolbar   (title + Export + Add Client buttons)
├── ClientsFilters   (search, industry, account manager, health min/max)
├── success/error banner (auto-dismisses after 3s)
├── ClientsTable     (sortable columns, hover-reveal row actions)
└── ClientsPagination
\`\`\`

### Filters & Sorting

`ClientsFilters` (`client/src/components/clients/ClientsFilters.js`) exposes:

- **Search** — matches name, email, or industry (`ILIKE` on the backend).
- **Industry** — fixed dropdown: SaaS, E-commerce, Healthcare, Finance, Education, Real Estate.
- **Account Manager** — populated from `fetchTeamMembers()`, filters by `clientManagedBy`.
- **Min/Max Health** — 0/25/50/75/100% buckets, filters `clientHealth`.

Any filter change resets `page` back to 1. `ClientsTable`'s column headers (Client Name, Industry, Services, Account Manager, Health) are clickable to sort — clicking the currently-active column flips `ASC`/`DESC`; clicking a different column switches to it and defaults to `ASC`. The "Actions" column isn't sortable.

### Backend

**File:** `server/src/routes/clientRoutes.js`

| Method | Path | Notes |
|---|---|---|
| `GET` | `/api/clients` | Paginated list. Params: `page`, `limit`, `search`, `sortBy`, `sortOrder`, `industry`, `managedBy`, `healthMin`, `healthMax`. |
| `GET` | `/api/clients/export` | Streams a CSV of the filtered (unpaginated) result set — triggered by the **Export** button. Non-admin exports omit the Invoices column. |
| `GET` | `/api/clients/:id` | Single client, full detail (used by the detail page). |
| `POST` | `/api/clients` | Create. |
| `PUT` | `/api/clients/:id` | Partial update — only fields present in the body are touched. |
| `DELETE` | `/api/clients/:id` | Permanent delete (no trash/soft-delete). |
| `POST` | `/api/clients/:id/upload-logo` | Multipart upload; stores the logo in the client's Google Drive folder and records the link on `Client.logo`. |

`GET /api/clients` skips decrypting the `credentials` JSON for every row in the list response (`formatArrayFields(c, { includeCredentials: false })`) — decryption only happens on the single-client detail fetch, since the list view never renders credentials and doing the AES decrypt work for every row on every page load would be pure waste.

**Role-based redaction:** the `invoices` field is stripped from every response (list, single, create, update) for non-admin roles, and a non-admin's attempt to set it on create is silently dropped. This mirrors the Invoices *tab* being admin-only on the detail page.

### Add/Edit Modal

`AddEditClientModal.js` handles both create and edit. Notable fields beyond the obvious contact info:

- **Logo** — uploaded separately from the rest of the form: the client record is created/updated first, then (if a logo file was picked) `uploadClientLogo` fires as a second request. If that second request fails, the client save itself is **not** rolled back — you get an alert saying "Client saved, but the logo failed to upload," and can retry the logo separately.
- **Client Since** — a manually-editable date, defaulting to today, distinct from `createdAt` (which is always "now" and can't represent a client onboarded before this CRM existed). Added in commit `3010657` alongside `website` and a proper multi-select `servicesSelected` dropdown.
- **Client Health (%)** — 0-100, freeform input, not derived from anything automatically. There is currently no logic anywhere that recalculates this from actual client activity — it's a manual number a team member sets.

---

## 2. Client Detail Page

**Files:** `client/src/app/clients/[id]/page.js` → `ClientDetailView.js` → `ClientDetailShell.js` → `ClientDetailContent.js`

### A static-export quirk worth knowing

`[id]/page.js` calls `generateStaticParams()` returning IDs `1`–`100` and sets `dynamicParams = false` — this app builds with `output: 'export'` (a fully static build), so **only client IDs 1 through 100 are servable**. Client `#101` and beyond will 404 at the routing level, regardless of whether that client actually exists in the database, until `generateStaticParams`'s range is widened and the site is rebuilt/redeployed. The actual client data itself is always fetched client-side at runtime (`fetchClientById` inside `ClientDetailView`), so this cap is purely about which numeric IDs Next.js will agree to route to, not about data freshness.

### Header

Rendered by `ClientDetailContent.js` above the tabs: logo (or an initial-letter placeholder if none uploaded), name, a health badge (Excellent/Fair/At Risk, same 80/50 thresholds used elsewhere in the app), a "Client since N days" badge, industry, and clickable email/phone. "Log Note" jumps straight to the Notes tab; "Edit Client" opens the same `AddEditClientModal` used on the list page.

### Tabs

Tab selection is plain `useState` in `ClientDetailShell.js` — **not** reflected in the URL. Refreshing the page or sharing the URL always lands back on Overview; there's no way to deep-link to e.g. the Invoices tab.

| Tab | Component | Admin-only? | Notes |
|---|---|:---:|---|
| Overview | `Overview.js` | | Health/services/renewal metrics, account manager card, real recent-activity feed from meeting notes |
| Proposal | `ProposalTab.js` | ✅ | |
| Credentials | `Credentials.js` | | Social/platform login credentials, AES-encrypted at rest (`utils/encryption.js`) |
| Brand Kit | `BrandKit.js` | | Logo/brand-asset gallery, stored in the client's Drive folder, deletes move files to Drive trash |
| Google Ads | `AdsTab.js` | | |
| Meta Ads | `MetaAdsTab.js` | | |
| Social | `SocialMedia.js` | | |
| Reports | `Reports.js` | | |
| Invoices | `Invoices.js` | ✅ | Real Document rows (`documentType: "invoice"`), populated by the Invoice Builder's "Save to Drive" action |
| Notes | `Notes.js` | | Meeting notes scoped to this client (`MeetingNote` model) |
| Renewal | `Renewal.js` | | |
| Content Calendar | `ContentCalendarTab.js` | | Same component/model as the standalone `/calendar` page, pre-filtered to this client |

Admin-only tabs are filtered out of the nav entirely for a team-member account (`tabs.filter(tab => !tab.adminOnly || isAdmin)`) rather than being shown-but-disabled — a team member has no way to discover Proposal or Invoices exist for a client unless told.

---

## 3. Redux / Service Layer

- `client/src/redux/slices/clientsSlice.js` — `fetchClients`, `fetchClientById`, `createClient`, `updateClient`, `uploadClientLogo`, `deleteClient`, `exportClients`.
- `client/src/services/clientService.js` — thin `fetch` wrappers, plus `sendDocumentEmail` (used by the Invoices tab to email an invoice PDF as a real attachment) and `uploadInvoiceToDrive`.

`exportClients` is a rare case of a thunk with a UI side effect baked into its `fulfilled` reducer: it converts the returned blob into an object URL, synthesizes an `<a download>`, clicks it, and revokes the URL — the actual file-save happens inside the Redux slice rather than the component.

---

## 4. Known Limitations

- **No deep-linking to a specific detail-page tab** — always opens on Overview.
- **Client ID cap of 100** from the static-export `generateStaticParams()` range — a real ceiling on how many clients can have a working detail page URL without a rebuild.
- **Client Health is entirely manual** — nothing computes or suggests it from actual account activity (payment status, engagement, renewal proximity, etc.).
- **No trash/undo on client delete** — unlike Documents (which move to Google Drive's trash), deleting a client from the list is immediate and permanent.
- **Logo upload can partially fail** — a client can be saved successfully while its logo upload fails, leaving the two operations out of sync until the logo is retried.
