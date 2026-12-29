# Atronz Pet Social

A pet social, mating, adoption, marketplace and pet-services app for pet owners.

**Status: frontend prototype running on mock data.** Every route is
implemented as an interactive demo, but there is no backend, no sign-in, no
real accounts, messaging, bookings or payments: data comes from
`src/data/mockData.ts`, all changes live in memory for the session and are
lost on reload.

This is a **separate application** from **Atronz Pet Health**
([atronz-pet-health](https://github.com/mohammedsalikps/atronz-pet-health)).
The two share the Atronz brand and a handful of UI conventions, but they are
independent projects with their own dependencies, navigation, data, build output
and Android package id — nothing here touches the Pet Health app.

| | Atronz Pet Health | Atronz Pet Social |
| --- | --- | --- |
| Repository | [atronz-pet-health](https://github.com/mohammedsalikps/atronz-pet-health) | this one |
| Android `appId` | `com.atronz.pethealth` | `com.atronz.petsocial` |
| npm package | `atronz-pet-health-app` | `atronz-pet-social-app` |
| Dev server | `http://localhost:5173` | `http://localhost:5174` |
| Accent colour | sage green | clay / terracotta |

Both dev servers can run at the same time, and both APKs can be installed on the
same device.

## Screenshots

Captured from the Android build running on an emulator. Everything shown is the
app's bundled demo data.

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/home-feed.png" width="200" alt="Home feed screen"><br><sub>Home feed with For You, Following and Nearby tabs</sub></td>
    <td align="center"><img src="docs/screenshots/discover.png" width="200" alt="Discover Pets screen"><br><sub>Discover Pets: demo-only notice, search, filters and compare selector</sub></td>
    <td align="center"><img src="docs/screenshots/matches.png" width="200" alt="Matches screen"><br><sub>Matches: received, sent and linked interests</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/messages.png" width="200" alt="Messages screen"><br><sub>Messages: demo conversation list with search</sub></td>
    <td align="center"><img src="docs/screenshots/my-pets.png" width="200" alt="My Pets screen"><br><sub>My Pets: pet cards with edit, active and remove actions</sub></td>
    <td align="center"><img src="docs/screenshots/marketplace.png" width="200" alt="Marketplace screen"><br><sub>Marketplace: demo notice, search, sort, filters and demo cart</sub></td>
  </tr>
</table>

## Stack

React 18 · TypeScript · Vite 5 · Tailwind CSS 3 · React Router 6 (`HashRouter`) ·
lucide-react · Capacitor 6 (Android project committed under `android/`).

## Getting started

```bash
npm install
npm run dev      # http://localhost:5174
```

| Script | What it does |
| --- | --- |
| `npm run dev` | Vite dev server on port 5174 |
| `npm run build` | Typecheck (`tsc -b`) then production build to `dist/` |
| `npm run lint` | Typecheck only |
| `npm run preview` | Serve the built `dist/` |
| `npm run cap:sync` | Build, then sync into the Android project |

## Project layout

```
src/
  assets/brand/    Atronz lockup and mark (shared artwork)
  components/
    common/        ModulePlaceholder, SafetyNotice
    feed/ discovery/ matches/ adoption/ services/ marketplace/ messages/ pets/
                   cards, dialogs and filter sheets for each module
    header/        SearchControl, NotificationButton, ProfileButton
    layout/        AppShell, Sidebar, MobileNavigation, TopHeader, PageHeading,
                   AppErrorBoundary, AndroidBackButton
    ui/            Avatar, Badge, Button, Card, ConfirmDialog, EmptyState, Logo,
                   Modal, SectionHeader, Skeleton, ToastViewport
  config/          navigation.ts — the single source of truth for nav
  context/         AppDataContext (mock app state), ToastContext
  data/            mockData.ts — offline-safe placeholder data
  hooks/           useMediaQuery, useOnClickOutside, useBackHandler
  lib/             api.ts (the data seam), utils.ts, androidBack.ts, and one pure
                   logic module per feature (feed, discovery, matches, adoption,
                   services, marketplace, messaging, pets)
  pages/           one file per route
  types/           domain types
```

## Routes

`HashRouter` is deliberate: Capacitor serves the built app from the filesystem,
where a history router breaks on reload and deep links.

| Route | Page | Status |
| --- | --- | --- |
| `/` | → `/feed` | redirect |
| `/feed` | Home | social feed: posts, reactions, comments, create and report dialogs |
| `/discover` | Discover | browse opted-in pets with filters; send interest, block, report |
| `/matches` | Matches | sent and received interests, accepted connections |
| `/adoption` | Adoption | listings with filters and saved items; demo application |
| `/services` | Services | provider listings with filters; demo booking request |
| `/marketplace` | Marketplace | demo products and a demo cart (no checkout, no payment) |
| `/messages` | Messages | demo conversations with threads; send, mark read, block |
| `/notifications` | Notifications | notifications produced by actions in this session; mark as read |
| `/pets` | My Pets | add, edit and delete the owner's pets |
| `/profile` | Profile | local demo account and privacy switches |
| `*` | Not found | — |

## Navigation

`src/config/navigation.ts` is the only place nav is defined. Ten destinations do
not fit a 320px bottom bar, so exactly five carry `inBottomBar` (Home, Discover,
Matches, Adoption, Messages). The rest are reachable from the desktop sidebar,
the mobile drawer, and the header (Notifications and Profile).

## Data

Everything comes from `src/lib/api.ts`, which returns mock objects after a short
delay. There is no network call anywhere in the app: no external APIs, no
analytics, no location services, no payments, no real accounts. Avatars fall
back to initials rather than fetching remote images, so the app renders
identically offline and inside the Android WebView.

Mutations (posts, interests, applications, bookings, cart, messages, pets,
privacy switches) are local to the session and are not persisted.

## Safety posture

- Location is **city level only**. Precise location is never requested or stored.
- Vaccination, neutering and health details are **owner-declared and unverified**;
  every screen that surfaces them carries a `SafetyNotice`.
- Discovery is **opt-in** and off by default.
- Contact requests require **mutual consent** before anything is shared.
- The marketplace has **no payment path** and will not until one is explicitly
  built and reviewed.

## Architecture

```mermaid
flowchart TD
  Mock["src/data/mockData.ts<br/>placeholder data"] --> Api["src/lib/api.ts<br/>async data seam (no network)"]
  Api --> Ctx["AppDataContext<br/>session state and mutations (in memory)"]
  Ctx --> Logic["Feature logic (src/lib)<br/>feed, discovery, matches, adoption,<br/>services, marketplace, messaging, pets"]
  Logic --> Pages["Pages (HashRouter)<br/>one per route"]
  Pages --> UI["Components<br/>cards, dialogs, filter sheets, ui primitives"]
  Pages -- "user actions" --> Ctx
  Nav["src/config/navigation.ts"] --> Shell["AppShell<br/>sidebar, bottom bar, header"]
  Shell --> Pages
  Build["vite build -> dist/"] --> Cap["Capacitor Android shell<br/>(android/, WebView)"]
```

## Android packaging

The Capacitor Android project is committed under `android/` (`appId`
`com.atronz.petsocial`, min SDK 22, target SDK 34). The manifest removes the
`INTERNET` permission, and `@capacitor/app` is used to handle the hardware back
button (`src/lib/androidBack.ts`). After changing the web app, rebuild and sync,
then open the project in Android Studio (requires the Android SDK):

```bash
npm run cap:sync
npm run cap:open
```

`qa-android/` holds screenshots from emulator test runs. No keystore or signing
configuration is committed; packaged binaries are git-ignored.

## Testing / verification

There is no automated test suite. The checks that exist, and that were run on
Node.js 22:

```bash
npm ci
npm run lint     # tsc -b --noEmit (type-check only)
npm run build    # tsc -b, then vite build into dist/
```

Both run in CI on every push to `main` and on pull requests
(`.github/workflows/ci.yml`). The Android/Gradle build is not part of CI. See
[CONTRIBUTING.md](CONTRIBUTING.md) for the setup and the checks to run before a
pull request.

## Build status

Typecheck and production build both pass. Verified with no horizontal overflow
at 320px, 375px and 1280px on every route.

## License

No license has been chosen yet; all rights reserved by the author until one is
added.
