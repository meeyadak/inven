## CodeGit Inventory Management System

### Executive summary
- **What it is**: An offline-first, multi-warehouse inventory and sales platform. Each warehouse can operate fully without internet. When connectivity returns, all changes sync to the cloud so the Super Admin has a real-time, centralized view.
- **Who it serves**:
  - **Super Admin (Supa Admin)**: Creates and manages warehouses; views daily/monthly analytics per warehouse; exports reports.
  - **Warehouse users**: Operate point-of-sale, purchasing, inventory, customers, suppliers locally, even when offline.
- **Why it matters**: Guarantees business continuity in low-connectivity environments while maintaining a single source of truth in the cloud.

### Key capabilities
- **Super Admin portal** (`/sup-admin`)
  - Create and manage warehouses (`/sup-admin/warehouses/add`).
  - Organization-wide dashboard with total users, warehouses, products, sales, customers, and recent sales (`/sup-admin/dashboard`).
  - Per-warehouse analytics and CSV exports (inventory, sales, monthly summary).
- **Warehouse app** (`/warehouse/[id]`)
  - Complete offline-first operations: sales, purchases, inventory, customers, suppliers, payment methods, receipt settings.
  - Daily and monthly sales analytics via a calendar view.
  - Auto-syncs local changes to the cloud when back online.
- **Reporting**
  - Daily and monthly sales analytics (offline and online views).
  - CSV exports for inventory, monthly summaries, and sales.
- **Synchronization**
  - Pull online master data (warehouses, users) into each warehouse's local database.
  - Push unsynced local transactional changes (products, customers, suppliers, sales, purchases, items, payment methods, balance payments) to the cloud.
  - Sync runs automatically in the background when online, or can be triggered on demand.

### Tech stack
- **Frontend/UI**: Next.js 15 (App Router, React 18), Tailwind CSS, HeroUI v2, lucide-react, framer-motion, next-themes, recharts
- **Backend/API**: Next.js Route Handlers (Node runtime), TypeScript
- **Databases**:
  - Offline (per warehouse): SQLite via Prisma client generated from `prisma/schema.prisma`
  - Online (cloud): PostgreSQL via Prisma client generated from `prisma/online.prisma`
- **ORM**: Prisma 6 with two generated clients (`generated/offline` and `generated/online`)
- **Auth**: next-auth (Credentials provider), bcryptjs password hashing (warehouse users)
- **Utilities**: p-map for controlled concurrency during sync, xlsx/CSV generation, QR code support

### Architecture overview
- **Separation of concerns**
  - The codebase defines two schemas that mirror each other: an offline schema (`prisma/schema.prisma`) and an online schema (`prisma/online.prisma`).
  - Each model includes `sync` and `syncedAt` fields to track synchronization state.
- **Runtime components**
  - Warehouse UIs operate against the local SQLite DB via the offline Prisma client.
  - Super Admin UIs operate against the cloud PostgreSQL DB via the online Prisma client.
- **Sync flow**
  - A background hook (`hooks/sync-data.tsx`) detects connectivity; when online it POSTs to `/api/syncNew` to run a full sync pass.
  - Sync uses controlled concurrency (p-map) and upserts to avoid duplicates and handle retries gracefully.

```
[Warehouse (offline)] --(auto-sync when online)--> [Cloud (online)] --(pull master)--> [Warehouse (offline)]
     SQLite (Prisma)                                  PostgreSQL (Prisma)            Warehouses, Users
     Products, Sales, Purchases, etc.                 Central source-of-truth        pulled to offline
```

### Data model (high-level)
- **Core**: `Warehouses` (unique `warehouseCode`), `users`, `Settings`, `ReceiptSettings`, `Product`, `Customer`, `Supplier`
- **Transactions**: `Sale`, `SaleItem`, `Purchase`, `PurchaseItem`, `PaymentMethod`, `BalancePayment`
- **Sync metadata**: Every entity has `sync: Boolean` and `syncedAt: DateTime?` to track pending changes.
- Models exist in both offline and online forms (offline: `Sale`, online: `Sale_online`) with analogous fields.

### Offline-first design
- **Local-first writes**: Warehouse operations write to SQLite immediately; the UI remains responsive without a network.
- **Change tracking**: Updates set `sync=false` and clear `syncedAt`. Helper functions in `lib/sync-helpers.ts` provide per-entity and batch helpers (e.g., `markProductAsUnsynced`, `markRelatedRecordsAsUnsynced`).
- **Background sync**: `hooks/sync-data.tsx` calls `/api/syncNew` at intervals when online. The API route (`app/api/syncNew/route.ts`) upserts unsynced offline records into the cloud.
- **Master data pull**: Warehouses and Users are pulled from cloud to local to keep assignments and settings in sync.
- **Concurrency & resilience**: `p-map` limits concurrent upserts to avoid pool exhaustion; explicit `$connect`/`$queryRaw` checks ensure healthy DB connections before syncing.

### Reporting and analytics
- **Daily analytics (offline)**: `GET /api/sale/daily-analytics` aggregates local sales by day; the `SalesCalendar` component renders daily totals, profit, and counts.
- **Daily analytics (online)**: `GET /api/sale/daily-analytics-online` provides the same for the cloud dataset, enabling Super Admin to review warehouse performance.
- **Super Admin dashboard**: `GET /api/dashboard/stats` returns totals and recent sales; `GET /api/warehouse/analytics` computes per-warehouse analytics and highlights top performers.
- **CSV export**: `POST /api/warehouse/reports/export` supports `inventory`, `sales`, and `monthly` reports for a warehouse and time period.

### Super Admin features (Supa Admin)
- **Create warehouse**: UI at `/sup-admin/warehouses/add`, API `POST /api/warehouse`. Automatically creates default `ReceiptSettings_online` for the new `warehouseCode`.
- **Monitor warehouses**: `/sup-admin/dashboard` shows KPIs, recent sales, and per-warehouse performance; drill-down to warehouse details.
- **Review daily/monthly reports**: Use the online analytics endpoints and CSV exports for month-based summaries.

### Warehouse app features
- Role-aware sections under `/warehouse/[id]`: products, sales, purchases, customers, suppliers, receipt settings, reports.
- Daily/monthly analytics via `SalesCalendar` bound to the offline analytics API.
- Auto-sync indicator via `components/system-status.tsx` and online status hook (`hooks/check-online`).

### Authentication & authorization
- **Credentials provider** via next-auth at `app/api/auth/[...nextauth]/route.js`.
  - Warehouse login validates against offline `users` with bcrypt hashes.
  - Super Admin login validates against online `superAdmin_online`.
- **Session model**: JWT strategy with `role` and `warehousesId` embedded for client-side checks.

### Environment & configuration
- `DATABASE_URL`: SQLite connection for offline Prisma client (e.g., `file:./prisma/dev.db`).
- `DATABASE_URL_ONLINE`: PostgreSQL connection for online Prisma client.
- `NEXTAUTH_SECRET`: Secret used by next-auth JWT.

### Developer workflow
- `npm run dev`: Generates both Prisma clients and starts Next.js with Turbopack.
- `npm run build`: Generates clients and builds the app.
- `scripts/check-db-connection.js`: Quick diagnostics to verify both DB connection strings and table access.

### Notable files & directories
- `prisma/schema.prisma` (offline, SQLite) and `prisma/online.prisma` (online, PostgreSQL)
- `lib/oflinePrisma.ts`, `lib/onlinePrisma.ts`: Prisma client initialization with eager `$connect` and graceful shutdown.
- `lib/sync-helpers.ts`: Utilities to mark records unsynced and summarize unsynced counts.
- `app/api/syncNew/route.ts`: Main sync endpoint (pull online masters → offline; push offline changes → online).
- `app/api/sale/daily-analytics*`: Offline and online daily analytics endpoints.
- `app/api/warehouse/reports/export/route.ts`: CSV export endpoint.
- `app/sup-admin/...` and `app/warehouse/[id]/...`: App routes for Super Admin and Warehouse experiences.

### Security considerations
- Warehouse user passwords are hashed with bcrypt and validated offline.
- Super Admin authentication currently compares plain password in code; recommended to migrate to hashed passwords in the online DB for parity and security hardening.
- JWT sessions include only required claims; prefer server-side authorization checks on API routes.

### Scalability & reliability
- Prisma dual-clients (offline/online) with explicit connection checks improve resilience.
- Sync uses upserts and small concurrency to reduce lock contention.
- The offline-first design keeps warehouses fully operational without internet; cloud reflects state once connectivity resumes.

### Limitations and roadmap
- Sync conflict resolution is effectively last-write-wins; a richer conflict policy (timestamps, per-field merge) can be added.
- `sync-middleware.ts` scaffolding exists but is commented out; enabling it would auto-mark related entities unsynced from API handlers.
- Improve Super Admin password storage to hashed values.
- Expand analytics (e.g., inventory aging, cohort revenue, purchase-to-sale lead time) and make charts live (some sample charts use static data).
- Client-side IndexedDB via Dexie is scaffolded but not currently leveraged; potential for richer offline UI caching.

### How to present this to stakeholders
- Start with the offline-first demo: disconnect the network, complete a sale, reconnect, and show the Super Admin dashboard updating after auto-sync.
- Create a new warehouse as Super Admin and show it arriving in the local warehouse list after the next sync.
- Export a monthly CSV for a warehouse and walk through the metrics and stock value.

### Appendix: Key API endpoints
- Sync: `POST /api/syncNew`
- Super Admin dashboard: `GET /api/dashboard/stats`
- Per-warehouse analytics: `GET /api/warehouse/analytics`
- Daily analytics (offline): `GET /api/sale/daily-analytics?warehouseId=WH-001&month=YYYY-MM`
- Daily analytics (online): `GET /api/sale/daily-analytics-online?warehouseId=WH-001&month=YYYY-MM`
- Warehouses: `GET|POST /api/warehouse`
- Reports export: `POST /api/warehouse/reports/export` (types: `inventory`, `sales`, `monthly`)