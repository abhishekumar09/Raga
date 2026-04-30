# DEMO · Clinical Workspace

A B2B healthcare SaaS UI demo — patient records, analytics, and operational tooling
in one refined interface. Built as a frontend assignment to demonstrate architecture
thinking and design quality.

---

## Quick start

```bash
npm install
npm run dev          # http://localhost:5173
```

**Demo credentials** (mock auth, no Firebase needed):

```
demo@demo.app
demo123
```

That's it — the app boots in mock mode and the seed data (22 realistic patients
with vitals histories, medications, and visit notes) is ready immediately.

---

## What's inside

### Pages

| Route          | Page              | Notes                                                            |
|----------------|-------------------|------------------------------------------------------------------|
| `/login`       | Sign-in           | Editorial split layout, validation, error states, demo fallback |
| `/dashboard`   | Home              | Stat cards, 30-day visit trend, critical-attention list, schedule |
| `/analytics`   | Analytics         | KPIs, multi-series trends, status mix, age × gender, top conditions |
| `/patients`    | Patient roster    | **Grid ↔ List toggle**, search, status & ward filters, detail drawer |
| `/settings`    | Settings          | Profile, notifications control, auth backend status              |

### Patient Details module (the assignment-required toggle)

- `Grid` view: cards with avatar, identity, primary condition, current vitals
- `List` view: dense data table with name, MRN, age, condition, physician, status, last visit
- Toggle in the page header (`<ViewToggle>`) — preference persisted to `localStorage`
- Search across name / MRN / condition; status + ward filters; reset chip
- Click any row/card → slide-in **detail drawer** with vitals sparklines, medications,
  visit timeline, allergies, and a "Send reminder" action that fires a real notification
- URL-synced selection (`?id=pt_0007`) so deep-links work

### Notifications & Service Worker

- `public/sw.js` registered automatically on app boot
- Permission requested explicitly from `/settings` (and on first "Send reminder" click)
- Two trigger paths exposed in the UI:
  1. **Dashboard → Send reminder** on the upcoming-appointments card
  2. **Patient drawer → Send reminder to physician**
  3. **Settings → Send test notification**
- All three flow through `dispatchNotification()` →
  `serviceWorker.ready` → `postMessage` → `registration.showNotification(...)`
- The service worker also handles `push` events, so a real Web Push backend
  could be wired up without code changes
- `notificationclick` focuses an existing window or opens the deep-link target

### State management — Zustand

Three feature-scoped stores, no global store:

- `features/auth/store.ts` — `user`, `status`, `error`; subscribes to the active backend
- `features/patients/store.ts` — `patients`, `search`, `statusFilter`, `wardFilter`,
  `viewMode`, `selectedId`; persists `viewMode` to `localStorage` via `persist` middleware
- `features/notifications/store.ts` — `items`, `permission`, `swReady`

Selectors (`useFilteredPatients`, `useWards`, `useSelectedPatient`,
`useUnreadCount`) live with their stores. Components subscribe to the
specific slices they need so re-renders stay narrow.

### Authentication

- **Firebase** (`firebase/auth`) when `VITE_FIREBASE_*` env vars are set
- **Mock fallback** otherwise — pure-JS, localStorage-backed, identical interface
- Both paths expose the same `AuthBackend` shape: `signIn`, `signOut`, `subscribe`
- Friendly error mapping in `firebase.ts::friendlyAuthError()` — Firebase's
  `auth/wrong-password`, `auth/too-many-requests`, etc. are translated to clinician-readable text

To use real Firebase:

```bash
cp .env.example .env.local
# fill in VITE_FIREBASE_API_KEY etc.
npm run dev
```

The Settings page shows which backend is active.

---

## Architecture

```
src/
├── app/                    Router, providers, ProtectedRoute, top-level pages
│   ├── router.tsx          BrowserRouter + lazy routes + SW registration
│   ├── ProtectedRoute.tsx
│   └── SettingsPage.tsx
├── features/               Feature folders — each owns its components/hooks/store
│   ├── auth/
│   │   ├── components/LoginPage.tsx
│   │   ├── firebase.ts     (Firebase + mock backends, friendlyAuthError)
│   │   └── store.ts
│   ├── dashboard/
│   ├── patients/
│   │   ├── components/{PatientsPage,PatientCard,PatientList,PatientDrawer}.tsx
│   │   ├── seed.ts         22 mock patients + analytics aggregates
│   │   └── store.ts
│   ├── analytics/
│   └── notifications/
│       ├── components/NotificationsPopover.tsx
│       ├── store.ts
│       └── sw.ts           (registerServiceWorker, dispatchNotification, perms)
├── shared/                 Cross-cutting code with no feature affinity
│   ├── ui/                 Button, Input, Card, Badge, Avatar, ViewToggle, Brand
│   ├── layout/             AppShell, Sidebar, Topbar
│   ├── lib/                cn, formatters
│   └── types/              Patient, AuthUser, etc.
├── index.css               Tailwind v4 @theme + design tokens + utilities
└── main.tsx
```

### Why feature folders

Each feature owns its slice of state, components, and integration code.
The directory boundaries map to Zustand store ownership — there is no shared
"types/index.ts" dumping ground or a global `useStore`. This makes it easy
to lift a feature out as a remote in a micro-frontend setup later: `features/patients`
already has zero imports from sibling features.

`shared/` is reserved for things truly used everywhere (the layout shell, button,
string formatters) — components live in feature folders by default, and only
graduate to `shared/ui` when a second feature needs them.

### Why Zustand (not Redux / Context)

- **Local reasoning.** Each feature's store is a plain function; no provider tree,
  no reducers, no middleware boilerplate. A new contributor finds `setSearch`
  with one click.
- **Selector ergonomics.** `useNotificationsStore((s) => s.items.length)` is
  the entire subscription contract — no `mapStateToProps`, no `useSelector` +
  shallow comparator dance.
- **Middleware only when warranted.** `persist` is opt-in per store; auth is *not*
  persisted client-side (the backend owns session state) but `viewMode` is.

### Design system

Tokens live in `src/index.css` under `@theme { ... }` — Tailwind v4's
CSS-first config means everything is one search away. Type uses **Fraunces**
(variable serif, with optical sizing for headings), **DM Sans** (UI body),
and **JetBrains Mono** (data). The palette is parchment / ink with deep
**teal** as primary and **saffron** as accent — picked deliberately to evoke
clinical calm without leaning on the default SaaS purple/blue. Fine
hairlines instead of soft shadows. Tabular numerals on every datum.

### Performance

- Routes are `React.lazy()`-loaded; the login bundle ships ~9KB gzipped without
  Recharts, the AppShell, or any patient data
- Patient seed data is in its own chunk so it's only fetched after auth
- Recharts-using pages (Dashboard / Analytics) share their chart bundle
- Animations are CSS keyframes (no JS animation library on the critical path)
- Fonts are self-hosted via Google Fonts CDN with `font-display: swap` and
  `<link rel="preconnect">` hints

---

## Deploy to Vercel

```bash
# install the Vercel CLI once
npm i -g vercel

# from the project root
vercel

# subsequent deploys
vercel --prod
```

`vercel.json` does two important things:

1. **SPA rewrites** — every non-asset URL serves `index.html` so client-side
   routing works on direct loads (`/patients?id=pt_0008`)
2. **Service-worker headers** — `Cache-Control: must-revalidate` so the SW
   actually picks up new versions, and `Service-Worker-Allowed: /` for scope safety

### Firebase env vars on Vercel

Project Settings → Environment Variables. Add `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`,
`VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_APP_ID` for **Production** + **Preview**.
Without them, the deployed app falls back to mock auth — useful for review screencasts.

### Netlify (if you prefer)

The same `vercel.json` rewrites translate 1:1 — add a `_redirects` file:

```
/*    /index.html   200
```

---

## Scripts

| Command           | What it does                                              |
|-------------------|-----------------------------------------------------------|
| `npm run dev`     | Vite dev server with HMR                                  |
| `npm run build`   | `tsc -b && vite build` — typecheck then bundle to `dist/` |
| `npm run preview` | Serve the production build locally                        |
| `npm run lint`    | ESLint over the repo                                      |

There is no test suite — the assignment didn't require tests, and adding a runner
this late would be busywork rather than coverage. If this graduated to a real
product, Vitest + Playwright would be the call.

---

## Tech stack

- **React 19.2** (new JSX transform, no `import React`)
- **TypeScript 6** with project references; build is strict
- **Vite 8** with `@vitejs/plugin-react` (Oxc)
- **Tailwind v4** via `@tailwindcss/vite` plugin and CSS-first `@theme` config
- **Zustand 5** for state, with `persist` middleware for view-mode preference
- **react-router-dom 7** for routing
- **firebase 12** for production auth
- **Recharts 3** for charts
- **lucide-react** for iconography
- **date-fns** for date formatting

---

## What was deliberately *not* built

- Tests. (See above.)
- Real-time data feeds — mock seed only.
- A backend. The patient list is in-memory.
- Internationalization — single locale (en).
- Dark mode — the parchment-light theme is the design.

These are the obvious next steps if DEMO graduated from "assignment" to
"product."
