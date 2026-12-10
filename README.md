# Smart Grievance Redressal & Fake Complaint Detection System

A government grievance portal. Citizens file complaints with a **photo and a location**. The system then:

1. **Categorises** the complaint (Roads, Water, Electricity, Sanitation, Public Safety, General) and sets a **priority**.
2. **Routes** it to the responsible government department.
3. **Detects duplicates.** It compares perceptual image hashes, location and text against recent complaints.
4. **Detects possible fakes.** It checks image metadata for editing software, runs Error Level Analysis (ELA) to find spliced regions, and spots the same photo reused for a different location.
5. Officers see only **their own department's** complaints. They review flagged items and update the status. Citizens track progress on a timeline.

Tech stack: **Next.js 16 (App Router) · React 19 · Tailwind CSS v4 · Prisma + PostgreSQL · Vercel Blob · Zod · TanStack React Query · Zustand · jose (JWT) · sharp**

---

## Getting Started

```bash
cd grievance-portal
npm install          # also runs `prisma generate`
cp .env.example .env # Windows: copy .env.example .env
npm run db:setup     # creates the schema + seeds demo users
npm run dev          # http://localhost:3000
```

Set `DATABASE_URL` and `DIRECT_URL` in `.env` to your PostgreSQL database before running database commands. For local photo uploads, set `BLOB_READ_WRITE_TOKEN` from your Vercel Blob store.

Other Scripts: `npm run build` / `npm start` (production), `npm run lint`, `npm test`, `npm run db:migrate` (apply committed production migrations).

### Demo accounts

| Role | Email | Password |
|---|---|---|
| Admin (all departments) | `admin@gov.in` | `ChooseARealPassword123` |
| Officer – Public Works Department | `pwd@gov.in` | `HS4ePIEDAo7nODok` |
| Officer – Water Supply & Sewerage Board | `water@gov.in` | `HS4ePIEDAo7nODok` |
| Officer – Electricity Department | `electricity@gov.in` | `HS4ePIEDAo7nODok` |
| Officer – Municipal Sanitation Department | `sanitation@gov.in` | `HS4ePIEDAo7nODok` |
| Officer – Police & Public Safety | `police@gov.in` | `HS4ePIEDAo7nODok` |
| Officer – General Administration | `admin-dept@gov.in` | `HS4ePIEDAo7nODok` |
| Citizen | `citizen@example.com` (or register a new one) | `HS4ePIEDAo7nODok` |

Officers can only see complaints from their own department; the admin sees all departments.

**Try the fake-detection:** file a complaint with a photo, then file another with the **same photo** but coordinates far away (e.g. 19.07, 72.87). The second one is flagged as *duplicate + suspicious*. A photo edited in Photoshop/GIMP/Snapseed (which write their name into EXIF) is also flagged.

---

## How the "AI" works (`src/lib/analysis/`)

All the checks are simple, explainable heuristics. No external AI service is used, so it runs offline.

| Check | Technique | File |
|---|---|---|
| Category & department | Keyword scoring over title + description | `categorize.js` |
| Priority | Urgent words (accident, danger, live wire…) | `categorize.js` |
| Duplicate photo | **dHash** perceptual hash (64-bit) + Hamming distance ≤ 6, plus SHA-256 for exact copies | `image.js`, `geo.js` |
| Same issue nearby | Same category within 150 m **and** similar image or similar text (Jaccard) | `index.js` |
| Photo reused elsewhere | Same photo, location > 1 km away → suspicious | `index.js` |
| Edited image | EXIF "Software" tag mentions an editor | `image.js` |
| Spliced region | **Error Level Analysis**: re-save at q90, compare 16×16 blocks; one block standing out > 2.2× from the 90th percentile → flag | `image.js` |
| Screenshot / Downloaded | No camera EXIF, PNG format, tiny resolution → lower score | `image.js` |

The ELA threshold was tuned on sample photos. Natural photos scored 1.0–2.1; spliced test images scored 2.4–3.1. A heavily compressed splice can slip under the threshold. Results are **advisory**: officers make the final decision.

---

## Project structure (feature-based)

```
src/
├─ app/                         # App Router (routes only)
│  ├─ (auth)/login, register    # route group + shared layout
│  ├─ complaints/               # list (SSR, ?status= filter), loading.js
│  │  ├─ new/                   # complaint form
│  │  └─ [id]/                  # dynamic route + error.js + not-found.js
│  ├─ dashboard/                # nested layout (officer RBAC)
│  │  └─ flagged/
│  ├─ api/                      # Route Handlers (REST)
│  │  ├─ complaints/route.js    # GET (filters)
│  │  ├─ complaints/[id]/route.js # GET, PATCH
│  │  ├─ me/ · auth/logout/
│  ├─ layout.js · page.js (ISR) · error.js · not-found.js · robots.js · sitemap.js
├─ features/
│  ├─ auth/        (schemas, server actions, AuthForm, useCurrentUser)
│  ├─ complaints/  (schemas, actions, queries, components, hooks, store)
│  └─ dashboard/   (React Query hooks, DashboardView, StatusUpdater…)
├─ components/     (Navbar, Providers, ui/ Button Field Card Badge States)
├─ context/        (ToastContext – Context API)
├─ hooks/          (useDebounce)
├─ lib/            (db, auth DAL, jwt, storage, constants, analysis/)
├─ proxy.js        (Next 16 "Proxy", formerly Middleware)
└─ instrumentation.js (server error logging)
prisma/schema.prisma · prisma/seed.mjs
```

---

## Syllabus coverage

### React

| Topic | Where |
|---|---|
| Arrow functions, `let/const`, destructuring, spread/rest, ES modules | everywhere, e.g. `features/complaints/actions.js` (`const { image, ...fields }`) |
| Array methods (`map/filter/reduce/sort`) | `DashboardView.js` (counts, sorting), `categorize.js` |
| Immutability, shallow copies, referential equality | Zustand store `setField`, optimistic update in `useComplaints.js`, `[...complaints].sort()` |
| SPA vs MPA, component architecture, JSX, Virtual DOM | App Router client navigation + Server/Client components |
| Feature-based folder structure | `src/features/*` |
| Props, composition, reusable components | `components/ui/*`, `ComplaintCard`, `StatusSelect`, config-driven `AuthForm` |
| Conditional rendering | Navbar (role-based links), dashboard loading/error/empty states |
| Lifting state up | `DashboardView` owns filters → `StatusSelect` is controlled by its parent |
| Tailwind, responsive breakpoints (`sm: md: lg:`) | all components |
| Accessibility & semantic HTML | `Field.js` (label/aria-invalid/aria-describedby), skip link, `role="alert"`, `<table caption>`, `aria-current` |
| Events, `useState`, batching, derived state | forms; `descriptionLength` is derived, not stored |
| `useEffect` + cleanup, dependency arrays | `useDebounce` (clearTimeout), object-URL revoke in `ComplaintForm` |
| `useContext` | `ToastContext.js` |
| `useMemo` / `useCallback` | `DashboardView.js`, `ToastContext.js`, `useRefreshUser` |
| Custom hooks | `useGeolocation`, `useDebounce`, `useComplaints`, `useCurrentUser` |
| Controlled vs uncontrolled | `ComplaintForm` text fields controlled; file input & `AuthForm` uncontrolled |
| Zod schema validation (client + server) | `features/*/schemas.js` |
| Fetch API, loading/error/empty states | `useComplaints.js`, `States.js` |
| Server state with React Query: caching, background refetch, optimistic updates | `features/dashboard/hooks/useComplaints.js` |
| Routing: dynamic routes, query params, nested/layout routes, protected routes | `complaints/[id]`, `?status=`, `dashboard/layout.js`, `proxy.js` |
| Code splitting / lazy loading | `next/dynamic` for `StatsBars` |
| Global state: Context vs Zustand vs server state | Toasts → Context; complaint draft → Zustand (`persist`); complaints → React Query |
| Env variables | `.env.example` (`NEXT_PUBLIC_*` vs server-only `SESSION_SECRET`) |

> Redux Toolkit is not used, to keep the app small. Zustand does the same job here (a slice of global state with actions). Switching to RTK would mean replacing `draftStore.js` with a `createSlice`.

### Next.js

| Topic | Where |
|---|---|
| App Router, file-based/dynamic/nested routes, layouts, route groups | `src/app/**` |
| Error & Loading UI | `error.js`, `loading.js`, `not-found.js` |
| SSG | `/login`, `/register` (static) |
| ISR | `/` → `export const revalidate = 60` + `revalidatePath("/")` on changes |
| SSR | `/complaints`, `/complaints/[id]`, `/dashboard/flagged` |
| CSR | `/dashboard` table (React Query) |
| Server vs Client Components | `"use client"` only where interactivity is needed |
| Route Handlers, REST, HTTP methods, dynamic handlers | `src/app/api/**` (GET/POST/PATCH, 400/401/403/404) |
| Server Actions, form handling, file upload, mutations | `features/*/actions.js` with `useActionState` |
| Optimistic UI | `useUpdateStatus` (`onMutate` / rollback `onError`) |
| Auth, sessions, protected routes, RBAC | `lib/auth.js` (DAL), `lib/jwt.js` (httpOnly JWT cookie), `proxy.js` |
| ORM, CRUD, DB connectivity | Prisma: `prisma/schema.prisma`, `lib/db.js`, `queries.js` |
| Image optimization | `next/image` everywhere (including uploaded photos) |
| Metadata API & SEO | root `metadata` with title template, `generateMetadata`, `robots.js`, `sitemap.js` |
| Proxy | `src/proxy.js` |
| Error logging | `instrumentation.js` (`onRequestError`) |
| Security | bcrypt hashing, httpOnly cookies, server-side re-authorization, path-traversal guard, MIME sniffing via sharp, security headers |
| Testing overview | `npm test` (Node's built-in test runner) |

Not included, to keep things minimal: parallel/intercepting routes, the Edge runtime and i18n.

---

## Deployment notes

- Vercel uses Neon/PostgreSQL for the database and Vercel Blob for complaint photos; set `DATABASE_URL`, `DIRECT_URL`, `SESSION_SECRET`, `NEXT_PUBLIC_SITE_URL`, and connect a Blob store to the Vercel project.
- Run `npm run db:migrate` against the production database before serving the app. Do not use `db:push` for production schema changes.
- Photo uploads are limited to 4 MB to fit Vercel's Server Action request limit. Blob photos use public URLs, as the existing upload route did; do not use this setup for sensitive/private evidence without adding access-controlled photo delivery.
- Officer and admin accounts are created by `npm run db:seed`. On a public deployment, set `SEED_PASSWORD` to a private password first; otherwise they get `password123`. Re-seeding does not change existing accounts.
- On Vercel, the `vercel-build` script applies migrations before building. On Render, use the build command `npm ci && npm run db:migrate && npm run build` and the start command `npm start`.
- The original SQLite database and local `uploads/` files are not automatically migrated to Neon or Blob.
