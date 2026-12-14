# WhereToEat — iOS App Spec (v3, Final)

## Overview

A weekly-cadence restaurant discovery and reservation iOS app. Every Monday at 6am it curates a swipeable list of restaurants for the upcoming weekend, handles reservations end-to-end with native payment, and sends day-before reminders.

---

## Welcome screen (first launch only)

`Views/Onboarding/WelcomeView.swift`, gated by `@AppStorage("has_seen_welcome")`. Shown once on first launch before login; a single "Let's eat →" CTA dismisses it permanently.

**Composition (animated in on appear):**
- Warm gradient background (shared `WarmGradientBackground` — matches Home + My List).
- Logo: `fork.knife.circle.fill` SF Symbol, dual-tone orange + peach, with a soft breathing scale loop (`1.0 ↔ 1.04`, 2.4s, repeats forever).
- Serif wordmark "WhereToEat" (`.system(size: 44, weight: .black, design: .serif)`) + two-line secondary copy "Curated NYC picks, fresh from Xiaohongshu creators."
- Three polaroid-style cuisine cards (🍣 Japanese, 🍝 Italian, 🌮 Mexican) fanned with `-10° / 0° / +10°` rotations, each a gradient tile + white caption. Spring-scale in with a staggered delay so they "deal" onto the page.
- Purple → orange gradient CTA "Let's eat →" (mirrors the Home "Find another restaurant" palette).
- Tagline "Over 100 spots · bookable on Resy & OpenTable".

**Animation timeline** (driven by `onAppear`):
1. `0.00s` — logo spring-scales from 0.6 → 1.0 and fades in.
2. `0.20s` — wordmark slides up (offset 24 → 0) + fades in over 0.5s.
3. `0.40s` — subtitle fades in.
4. `0.55s – 0.91s` — polaroids fan in one at a time (spring, 0.12s stagger).
5. `1.15s` — CTA + fineprint slide up + fade in.
6. From mount onward — logo breathes on a 2.4s loop.

**Routing** — `RootView` order is now: `WelcomeView` (first launch only) → `LoginView` (unless signed in or "Continue as guest") → `HomeView`. Tapping "Let's eat" sets `has_seen_welcome = true` with a 0.35s opacity+scale transition into the next screen.

## Multi-page onboarding (deferred)

The old multi-page onboarding flow (party size / dietary prefs / payment / permissions) is **skipped on entry**. `UserProfile.load()` supplies the defaults that would have been collected (party size 2, no dietary restrictions); those surface wherever they matter — notably the `ConfirmBookingForm` stepper. Users can change them later in Settings. `OnboardingContainerView` is kept in the project for easy re-enable.

Defaults for the fields an onboarding flow would have collected come from `UserProfile.load()`:

| Field | Default | Where it surfaces today |
|---|---|---|
| Dietary preferences | None | Settings → Dietary Preferences (editable any time) |
| Default party size | 2 | `ConfirmBookingForm` Stepper pre-fill; editable per-booking |
| Default payment method | None | Not asked — deposit flow is deferred (see Task 2) |
| Notification permission | Prompted lazily | On first `ReservationViewModel.saveManualBooking` when we schedule the T-24h reminder |
| Location permission | Prompted lazily | On first Discovery load if the user opted into geo-filtered picks |

**Dietary preference options** (when surfaced in Settings): No restrictions · Vegetarian · Vegan · Halal · Kosher · Gluten-free · Dairy-free · Nut-free · No shellfish · No pork.

**Cuisine preferences** — not collected up front. Instead, Home + Discovery infer them from what the user swipes right on / books over time. Filtering is done per-view via the cuisine chip row on Discovery.

---

## Location Configuration

- **Default:** device's current location (CoreLocation significant-change, updated daily)
- **Override:** user pins a specific city in Settings → persists until cleared
- **Eater city:** auto-resolved from current location or city override (no separate config)
- Active override shown as banner in-app: *"Showing restaurants in New York, NY"*
- **City picker (2026-11-26, GPS default 2026-11-27).** The weekly deck is per city: `nyc` (New York), `bay` (SF Bay Area) or `la` (Los Angeles incl. Orange County, iOS from TestFlight build 48); more cities are on the way (`agent_docs/multi-city-expansion.md`). **The deck city, including Home's "This week's picks", is the city picked in Settings → City, else the user's GPS city, else New York.** The GPS city is the supported city whose bounding box contains the fix (`WeeklyRestaurantService.cityKey(for:)`). A fresh fix is requested every time the app comes to the foreground. The city is chosen in **Settings → City** (moved from a Pick-page toolbar popover on 2026-11-27; the Pick page no longer has a city button). The section lists **"Current location"** ("Near <city>", or "Not near a supported city · New York"), which clears the explicit pick and follows GPS, then one row per city in `WeeklyRestaurantService.cities`, the cities that have data in the DB (New York · "5 boroughs", Bay Area · "SF & the Bay", Los Angeles · "LA & Orange County"; LA was added in build 48; its data is live in prod since 2026-11-27, with no booking links yet), with a check on the current choice. The old free-form "Change city" geocoder search (`CityOverrideView`) is removed so only DB cities can be picked; a legacy `locationOverride` from older builds shows as a row with Clear, and picking any city clears it. An explicit pick is persisted in UserDefaults (`selected_city`); with none saved, the deck follows GPS. On a switch, `WeeklyRestaurantService.selectCity` resets to `building` and re-bootstraps. Home, Pick and Find all follow: Home and Pick clear their borough / neighborhood / cuisine chips, Home reloads the region list (`/api/locations?city=`), Pick rebuilds its deck, and the Find map frames the city: once the list loads it fits every restaurant whose coordinates fall inside the city's plausibility box, with the pins kept above the bottom panel. It zooms to the user's GPS position instead when that's inside the selected city. Bay Area regions fill the "borough" slot: San Francisco · East Bay · Peninsula · South Bay · North Bay. LA regions: Los Angeles · San Gabriel Valley · Westside · South Bay · Orange County · Other. In-flight weekly requests for the previous city are discarded when they land, so a late response can't overwrite the new city's deck. The "Only show bookable restaurants" setting is skipped for a city with **no** Resy / OpenTable links at all (Bay Area before its booking backfill), so the deck isn't empty. See `agent_docs/bay-area-expansion.md`.

---

## User Identity & Per-User Data

Apple and Google Sign-In are both wired (see § Sign-in providers below). Signing in is optional: guests ("Continue as guest") stay on an **anonymous device-scoped UUID**. This is enough to persist reservations and favorites server-side without a login screen, and it leaves a clean upgrade path — swap the anonymous id for the real Apple/Google subject id during sign-in.

### iOS: `IdentityService`

- `ios/WhereToEat/Services/IdentityService.swift`
- Generates a UUID the first time it's accessed and stores it in the Keychain:
  - `kSecClass = kSecClassGenericPassword`
  - `kSecAttrService = "com.wheretoeat.identity"`
  - `kSecAttrAccount = "anonymous-user-id"`
  - `kSecAttrAccessible = kSecAttrAccessibleAfterFirstUnlock`
- The id survives app reinstalls on the same iCloud device.
- `APIClient` attaches `request.setValue(IdentityService.shared.userId, forHTTPHeaderField: "X-User-Id")` to **every** outbound request.
- `RootView.task` touches the id on launch and then calls `ReservationService.shared.syncFromServer()` so a fresh install / second device can hydrate its local `WeeklySession` cache from the backend.

### Backend: `withUser` middleware

- `backend/api/_lib/withUser.ts` wraps every user-scoped handler.
- Reads `X-User-Id`. Responds `400 MISSING_USER_ID` if absent or shorter than 8 characters.
- Upserts the `users` row (Postgres):
  ```sql
  INSERT INTO users (id) VALUES ($1)
  ON CONFLICT(id) DO UPDATE SET last_seen_at = now()
  ```
- Forwards the id to the handler as a third argument.

### Schema

User-scoped tables are defined in `backend/scripts/migrate.ts` (SQLite) and `backend/scripts/migrate-cloud.ts` (Neon). They are: `users` (id, display_name, created_at, last_seen_at), `user_reservations` (one row per booking, FK `user_id`, indexed on `(user_id, datetime)`), `user_favorites` (PK `(user_id, restaurant_id)`), `user_blocked_restaurants` (PK `(user_id, restaurant_id)` + optional `blocked_until` for time-limited blocks; null = block forever). Check the migrate scripts for the live column list.

### Source of truth + sync contract

- **Local (iOS) is the source of truth for the write path.** `ReservationViewModel.saveManualBooking` persists to `WeeklySession` (UserDefaults) synchronously, then posts to `/api/user/reservations` fire-and-forget. If the push fails, nothing is rolled back — the user's booking is already saved. Blocks follow the same pattern (`DiscoveryViewModel.block()` updates local `swipedCards` + `remoteBlockedIds` immediately, then fire-and-forget POSTs to `/api/user/blocks`).
- **Backend is the source of truth for hydration.** On launch, `RootView.task` calls `ReservationService.shared.syncFromServer()`. Rows from `GET /api/user/reservations` are bucketed into their owning week-of-Monday `WeeklySession` and upserted by id, then `.weeklySessionUpdated` is posted so `HomeView` and `BookingsListView` re-render. The Discovery deck additionally pulls `GET /api/user/reservations` + `GET /api/user/blocks` in parallel on each `loadCards` so the filter set stays fresh. It builds the deck from the last-known ids first and doesn't wait for those requests (see § Deck filter sources).
- **Favorites** share the same pattern; only the storage endpoints ship today (UI for remote-synced favorites is deferred until auth lands).
- **Seen-today** is deliberately device-local (`SeenService` in `UserDefaults`) and is **not** synced — cross-device repeat cards within a single day are an acceptable tradeoff versus per-swipe DB writes. TTL is 1 day by construction (keys are stamped with the ISO date; older keys GC'd on next read).

### Sign-in providers

`LoginView` shows **Sign in with Apple** (native `ASAuthorizationController`) and **Sign in with Google** (`GoogleSignIn-iOS` SDK 7.x via SPM, `GoogleSignInIntegration.swift`; wording matched to Apple's button 2026-12-15, was "Continue with Google"), then "Continue as guest". Settings → Account shows "Sign in with Apple or Google" for guests, which re-opens the same login gate.

Both providers end in the same exchange: `AuthService.exchange(provider:idToken:displayName:)` → `POST /api/auth/login { provider, idToken, anonymousUserId, displayName? }`. The backend verifies the token against the provider's JWKS, upserts the `users` row (by `apple_sub` / `google_sub`), migrates `user_reservations` + `user_favorites` from `anonymousUserId` to the verified id, and returns `{userId, displayName, email, emailVerified, provider}`. iOS swaps the Keychain id for `userId` and sets `AuthService.state = .authenticated(…, provider: "apple" | "google")`.

Google config:
- iOS OAuth client id `617615737877-0pdsb8nrjnosdhnsebn794501t1o5m52.apps.googleusercontent.com` (GCP project shown to users as "WhereToEat App"). Lives in `WhereToEat/WhereToEat/Info.plist` (merged into the generated plist via `INFOPLIST_FILE`) as `GIDClientID`, plus the reversed id `com.googleusercontent.apps.617615737877-0pdsb8nrjnosdhnsebn794501t1o5m52` as a `CFBundleURLTypes` scheme. The OAuth redirect is forwarded with `.onOpenURL { GIDSignIn.handle }` in `WhereToEatApp`.
- Backend: `GOOGLE_IOS_CLIENT_IDS` (comma-separated accepted `aud` values) must contain that client id. Apple uses `APPLE_BUNDLE_IDS`.
- Cancelling the Google sheet is silent (no error banner). Sign out also calls `GIDSignIn.signOut()` so the next Google sign-in shows the account picker.

### Why an anonymous id today

- Unblocks "cross-device booking list" + "backend-truth bookings" now, with zero auth UI surface.
- When the user signs in with Apple / Google, the login flow performs:
  1. Verify the identity token (JWKS).
  2. `UPDATE users SET id = :subjectId WHERE id = :anonymousId` (single transaction, cascades via FK in Neon).
  3. Client swaps the Keychain id for the subject id, keeping future `X-User-Id` headers stable.

---

## Tab bar (4 tabs)

The app's bottom navigation has four root tabs, in this order:

| # | Tab | Icon | Root view | Purpose |
|---|---|---|---|---|
| 0 | **Home** | `house.fill` | `mainTab` (greeting + bookings + picks) | Overview surface — greeting, upcoming reservations, three curated picks, gradient CTA into Pick |
| 1 | **Pick** | `flame.fill` | `DiscoveryContainerView(viewModel: pickVM)` | The Tinder-style swipe deck (formerly reachable only via Home's CTA push). No city button since 2026-11-27: the deck city is set in Settings → City. |
| 2 | **Find** | `map.fill` | `FindView` | Map of the selected city's restaurants + bottom-sheet list with cuisine filter chips. |
| 3 | **My List** | `heart.text.square` | `CustomListView` | User's saved restaurants. |

`HomeView` owns the `TabView` and lifts `pickVM: DiscoveryViewModel` + `customListVM: CustomListViewModel` as `@StateObject`s so Pick / Find / My List share the same custom-list cache and Pick keeps its deck position across tab switches. Tab-switch buses: `.switchToMyList`, `.switchToPick`, `.switchToFind` — Home's gradient CTA + stats pills now post `.switchToPick` instead of pushing a NavigationStack destination.

## Find tab

Map-of-NYC + bottom-sheet list, modeled on Resy / OpenTable's "Search" surface. No search bar, no date pill — pure browse.

**Layout:**
- Full-bleed `Map` (Apple Maps via SwiftUI `Map(position:selection:)`) centered on Manhattan (40.7308, -73.9973, 0.10° span). Each restaurant with non-zero coords renders as a `FindMapMarker` — red filled circle, 2pt white border, drop shadow. Selected pin scales 16→22pt and gains an orange glow ring.
- **Clustering (2026-11-27, FIND-1).** Pins no longer pile up: `FindViewModel.clusters(cellLat:cellLng:)` groups pins greedily in screen space (radius ≈ 60 pt converted to degrees from the current visible span and the map's size; pins visited in deck-rank order, each joins the first cluster whose seed is within one radius). A group of 2+ draws as an orange numbered bubble (`FindClusterMarker`, 32–44 pt by count); tapping it zooms to fit its members ×2.2 (min span 0.004°) so they split. The selected restaurant is never clustered. Name labels show only on the selected pin (labels on every pin were most of the clutter). Clusters recompute when a pan / zoom ends (`onMapCameraChange(.onEnd)`).
- Floating `ScrollView(.horizontal)` of cuisine chips at the top (`ultraThinMaterial` background) — same `CuisineChip` palette as Discovery for visual consistency, but local to the Find file.
- Bottom sheet (`.presentationDetents([.height(96), .medium, .large])`, `presentationBackgroundInteraction(.enabled(upThrough: .medium))`):
  - Peek (96pt): `"N restaurants"` label + drag handle.
  - Medium / large: scrollable `LazyVStack` of `FindRestaurantRowView`. Each row shows name (title3 bold), `Cuisine · Neighborhood` line, italic XHS excerpt (2-line clamp), and an 88×88 photo on the right.
  - Tap on row body → centers + zooms the map on that restaurant + highlights its row (tan card-border tint).
  - Tap on photo → opens the unified `RestaurantDetailView` sheet (full booking flow available).
- Map and list are linked: tapping a pin scrolls its row into view; selecting a row centers the map on the pin.

**Excerpt selection** (per row): highest-likes `xhs_sources` row where `source_type = 'xiaohongshu'`. Falls back to the legacy `recommendation` denormalized field for older cached rows.

**Source filter parity:** Find honors `UserProfile.discoverySources` — same toggle that controls Home + Discovery. Cuisine chip set is alphabetical across known cuisines.

**Coordinates pipeline:**
- Backend: `xhs_restaurants.latitude` + `longitude` (DOUBLE PRECISION on Neon, REAL on SQLite). Populated by `placesEnricher.searchPlace` from the new-API `places.location` field. Pipeline + import-xhs both write coords on insert/upsert.
- iOS: `WeeklyRestaurant.latitude` / `longitude` are optional Doubles. `toRestaurant()` populates `Coordinates` with them or falls back to `(0, 0)` (which Find then drops from the map; the row still appears in the list).

**Backfill:** `npm run backfill-coords` (`scripts/backfill-coords.ts`) walks every `xhs_restaurants` row with a `google_place_id` but missing coords, calls Places "Place Details" with the `location` field mask (1.2s delay between calls), and writes lat/lng. Idempotent.

## Home Screen

The first screen the user sees every time they open the app. Layout reacts to whether any upcoming reservations exist.

### Headline

- **Greeting** (large title): `"Good morning" | "Good afternoon" | "Good evening"` — time-of-day aware (5–11 morning, 12–16 afternoon, 17–4 evening). When the user is signed in via Apple or Google, the greeting personalises to `"<TimeOfDay>, <FirstName>!"` using the first whitespace-separated token of `AuthService.shared.state.displayName`. Guests / unauthenticated users see the bare `"Good morning"` form (no trailing comma).
- **Subhead** (title3, secondary):
  - 0 bookings → `"No upcoming reservations yet."`
  - 1 booking → `"You have 1 upcoming reservation."`
  - 2+ bookings → `"You have N upcoming reservations."`

Top-right toolbar: calendar icon → My Bookings, gear → Settings.

**Background.** A warm peach-cream `WarmGradientBackground` is applied to the `TabView` root (not just the inner ScrollView) and the UITabBar is configured with a transparent appearance, so the gradient bleeds edge-to-edge — no white sliver above the tab strip.

### Upcoming reservations (shown at the top if any)

All upcoming reservations render as a vertical stack of full-bleed hero cards directly under the headline, sorted by reservation datetime ascending — soonest on top. Each card shows restaurant photo, name, day, time, party size; tap opens My Bookings.

### This week's picks (always-expanded, reservation-aware count)

Curated cards under a static `"This week's picks"` header. The section is **always expanded** — there is no longer a collapse chevron or tap-to-toggle (the previous reservation-aware default-collapse behavior was removed because the picks section now sizes itself to the booking context).

**Slot count** depends on whether the user has an upcoming reservation:

- **No upcoming reservation** → 3 slots (Top Pick / New This Week / Hidden Gem).
- **Has ≥1 upcoming reservation** → 1 slot (Top Pick only). The picks section sits below the booking cards on Home, so a single follow-up suggestion keeps the section short.

| Slot | Label color | Rule |
|------|-------------|------|
| **Top Pick** | orange | **Daily-deterministic draw from the top 25% of the filtered pool** (`hash(yyyy-MM-dd + userId)` via a stable FNV-style combine). Same user, same day → same restaurant; tomorrow → different restaurant. Quality stays high because the lottery is restricted to the top quartile, not the long tail. |
| **New This Week** | green | Highest-ranked restaurant with `post_created_at` in the last 14 days. Falls back to the next top-ranked restaurant when no recent posts exist. (3-slot mode only.) |
| **Hidden Gem** | purple | Mid-ranked (20–60% percentile) restaurant that has a bookable link (Resy / OpenTable). Chosen with the same daily seed as Top Pick. (3-slot mode only.) |

**No gray photo tiles (2026-11-27).** Home picks only use restaurants with a photo URL. `HomeViewModel.verifyPickPhotos()` loads each pick's photo through `ImageCache` (which also warms it). If the server answers with an HTTP error (`ImageCache.HTTPStatusError`: 404 expired, 403 blocked store) or a non-image, that restaurant is excluded and the slot redraws, and the replacement gets the same check. That covers the sticky Top Pick too. Offline errors don't exclude anything. At most 30 swaps are made, so a wholesale photo outage doesn't walk the whole deck; past that, the placeholder shows.

**Shared filter set** (same as the Discovery deck):
- Server-side `user_reservations` — drop anything the user has already booked.
- Server-side `user_blocked_restaurants` (with `blocked_until` in the future) — drop active blocks.
- On-device `SeenService.seenToday()` — drop anything already dealt today.
- Local `WeeklySession.swipedCards` — drop this-week's dislikes and unexpired local blocks.
- If the user has `UserProfile.showOnlyReservable = true`, drop non-bookable restaurants from the pool entirely.
- `UserProfile.discoverySources` — drop any restaurant that has zero source rows whose `source_type` is in the user's enabled set. Defaults to all-on (`xiaohongshu` + `eater` + `resy_blog`); if the user disables every source the feed empties out by design.

**Tap a pick** → `RestaurantDetailView` sheet (unified booking surface; see Task 2).

### Trending now (2026-11-27, HOME-1)

Horizontal rail under This week's picks, header "Trending now 🔥". Restaurants from the most recent popular 小红书 posts, computed on the device from `/weekly` `sources[]` (no backend change).

- **Score:** each 小红书 post scores `log10(1 + likes) × 0.5^(ageDays / 14) / √(restaurants in the deck that share that post URL)`; a restaurant takes its best post. Logs tame viral outliers, the 14-day half-life favors recency, and the √ split stops one roundup post from filling the rail.
- **Window:** posts from the last 30 days; widens to 60, then 90 if fewer than 4 restaurants qualify. Fewer than 4 at 90 days → the section is hidden.
- **Mix:** at most 2 per cuisine and 1 per post, up to 8 cards.
- **Filters:** same shared filter set as the picks plus a working photo; restaurants already in This week's picks are excluded. Cards rendered today stay even after the user opens them (seen-today is skipped for ids in `home.trendingShown.<day>.<user>`).
- **Card:** 160 × 210, photo, name, neighborhood, heat line `🔥 2.3k · 4d ago` (likes and age of the winning post). Tap → `RestaurantDetailView`.
- Post dates parse with fractional seconds (`2026-10-15T10:45:51.000Z`).

The old purple→orange "Swipe through all N picks →" gradient CTA was **removed** (2026-11-27). The deck is reached from the Pick tab or the `🍽 N picks` stat.

### Stats row

Two tap-through pills below Trending now: `🍽 N picks` opens the Discovery deck, `📍 N saved` switches to the My List tab (via a `.switchToMyList` NotificationCenter bus).

Styled like the pick cards (2026-11-27): cream `homeBgBottom` fill, 1 pt `cardBorder` hairline, soft shadow, 16 pt corners, and a trailing chevron. They used to be flat `systemGray6` blocks that read as cold gray on the cream page.

### I'm feeling lucky (2026-11-27, HOME-1) — last card on Home

One card (`LuckyCard`) that picks a restaurant for you. Design: `agent_docs/home-trending-and-lucky.md`.

- **Look (Peach card):** light mode = peach → cream wash `#FFDBB5 → #FFF1DD` with the sienna `cardBorder` hairline, cocoa title "Can't decide?", orange caption "I'm feeling lucky". Dark mode = warm charcoal `#2A201A → #241C17` with a 25% orange hairline, cream `#F4EADF` title, `#3A2E26` chips with peach text. A fan of two candidate photos behind a face-down orange "?" card.
- **CRAVING chips:** `Surprise me`, then the user's usual cuisine marked ✨, then the other cuisines with at least one candidate, by candidate count. The usual cuisine is inferred: confirmed bookings weigh 3, My List saves 2, right-swipes in the last 30 days 1; needs 2+ signals and the cuisine must exist in the city.
- **WHERE chips:** `Near me` (only when some deck restaurant is within ~10 mi of the phone), `All of <city>`, then the city's regions that have a match for the chosen cuisine (empty regions are left out, except the one currently selected). Region chips show a ▾; picking one opens a **NEIGHBORHOOD** row (2026-11-27): `All of <region>` plus that region's neighborhoods with a match for the cuisine, in `/api/locations` canonical order (unknown names last, A–Z). The region chip stays highlighted while one of its neighborhoods is picked. A neighborhood with no match turns the button into "Widen to all of <region>". Stored as `hood:<region>|<name>` in `lucky.place.<city>`. Both chip rows scroll edge to edge inside the card and keep the selected chip scrolled into view.
- **Near me radius:** 1 mi (NYC) / 3 mi (other cities), doubling up to 3 times until 3+ candidates, else the whole city.
- **Selection** is saved per city (`lucky.cuisine.<city>`, `lucky.place.<city>`). First-run default: usual cuisine (else Surprise me) + Near me (else the whole city).
- **Button:** orange "Roll the dice" with "N spots within X mi · N rolls left". With 0 matches it becomes "Widen to all of <city>" (or "Try Surprise me" when already city-wide) and the meta line is hidden so the label isn't truncated. After 3 rolls a day (1 + 2 re-rolls, `lucky.rolled.<day>.<user>`) it becomes "Swipe the deck". Chip taps never roll.
- **Picking:** candidates = shared filter set ∩ working photo ∩ cuisine ∩ place, minus restaurants already rolled today. Weighted random: deck rank (1 → 0.2) × rating (≥4.5 ×1.3, <4.0 ×0.6) × bookable ×1.5.
- **Roll screen (`LuckyRollView`, full-screen cover):** ~1.2 s of up to 7 photos flipping and slowing down (light haptic per tick, success haptic on land), then photo, name, `Cuisine · Neighborhood · 0.6 mi`, rating, top quote, **Book this one** (pushes `RestaurantDetailView`) and **Roll again · N left**.


### Background

Home has a warm vertical gradient behind the scroll content — sets a "food app" tone on open without competing with the hero cards / pick rows (which keep their own white or photo backgrounds so they still pop). The same palette is reused on **My List** so both tabs share one visual signature.

- **Light mode** — flat cream `#FFF0D9` (the `homeBgMid` stop). The earlier three-stop gradient (peach `#FFDFBB` → cream `#FFF0D9` → near-white `#FFFAEE`) introduced a visible seam where the peach met the near-white that read as "weird" on the device, so the wash is a single calm cream now.
- **Dark mode = Low light (2026-11-27, DARK-4, current).** A tonal warm-gray theme, same on all four tabs: page `#14110F` (`homeBgMid`), cards `#2A231E` (`homeBgBottom`, `Color.surface`; brightened from `#1F1A17` on user request), raised surfaces `#312822` (`homeBgTop`, `detailBgTop`, Lucky card), insets `#3A302A` (`surfaceMuted`), Find's list panel `#2A231E` (`Color.listPanel`; cream in light, unchanged), hairline = warm white at 7% (`cardBorder`), tab bar `#1A1613` (`tabBarFill`). Navigation titles use warm off-white `#EDE4D8` (`UIColor.ink`). Photos render ~8% dimmer in dark (`CachedAsyncImage` `.brightness(-0.08)`). Slot labels soften in dark: NEW THIS WEEK `#8FC79A`, HIDDEN GEM `#B9A6F0`. Lucky card dark = raised `#312822` with a 35% orange hairline and `#3A302A` chips. The DARK-2 "bright cards on a dark page" approach (`.brightCard()`) was removed.
- **One accent across all tabs, both themes (2026-11-27).** The `AccentColor` asset was empty (iOS blue). It is now orange `#FA7A1A` (light) / `#F0843C` (dark), so the tab bar selection, back buttons, Book buttons, toggles, checkmarks, the Find recenter button and Pick's Reset button all share it. Pick's borough chips switched from purple to the accent; `LuckyCard.orange` aliases `Color.accentColor`.
- **Superseded dark passes (2026-11-27): DARK-1 warm charcoal, DARK-2 bright cards.** Page `#161210` (`homeBgMid`), cards `#221C18` (`homeBgBottom`, lighter than the page so they read as raised), accent surfaces `#2A201A` (`homeBgTop`, `detailBgTop`), hairline = cream at 10% (`cardBorder`), tab bar `#161210`. Detail and Discovery gradients use the same charcoal family (no more dark mint / dark forest). Chips, pills and small buttons use `Color.surface` (white in light, `#221C18` in dark) and placeholders `Color.surfaceMuted` (`systemGray6` / `#2A201A`) instead of `systemBackground` / `systemGray6`, which were pure black and looked like holes. Replaced the old cocoa `#1E1209` page with near-black cards, which the user found ugly. Since 2026-11-27 the app is **light by default**; dark mode shows only when Settings → Appearance is Dark, or Match system with iOS in dark mode.

Implementation: a single shared `WarmGradientBackground` view (defined in `HomeView.swift` alongside the `Color.homeBg{Top,Mid,Bottom}` dynamic-color extension; the `Top`/`Bottom` shades are kept around for one-off accents but the background itself uses only `homeBgMid`). Each consumer applies `.background(WarmGradientBackground().ignoresSafeArea())` + `.scrollContentBackground(.hidden)` on its scrolling container so the wash shows through instead of the default `systemBackground`. On `CustomListView`'s `List`, each row explicitly keeps `.listRowBackground(Color(.systemBackground))` so rows still read as raised cards over the warm wash.

### Filter chips

Filter chips (cuisine, borough, neighborhood) are **not shown on Home**. They live on the Discovery screen (`DiscoveryContainerView`) — next to the card deck where they're useful. Home stays focused on greeting + reservations + the one "Find another restaurant" CTA.

### Data source

- Upcoming reservations are computed from **every** persisted `WeeklySession` (`WeeklySession.allReservations()` scans `UserDefaults` keys prefixed `weekly_session_`) and deduplicated by id. A booking made today for next Saturday is persisted under next Monday's key, so aggregating across buckets is mandatory — otherwise the subhead count and the cards under it would disagree.
- Local save is synchronous and unconditional; the backend push is fire-and-forget (see User Identity & Per-User Data).

### Photo Policy — always use Google Maps

Restaurant photos throughout the app (home screen hero, card face, expanded card) are always sourced from **Google Places API** only.

- Do not use Yelp photos, Xiaohongshu images, or scraper-sourced images as the primary photo
- Google Places photo URL is fetched during the XHS pipeline (Places enrichment step) and **stored directly in the `xhs_restaurants` DB table** as `photo_url TEXT`
- Photo URL format: `https://places.googleapis.com/v1/{photoName}/media?maxWidthPx=800&key={API_KEY}` — constructed from the `photos[0].name` field returned by `places:searchText`
- If Google Places returns no photo, show a neutral placeholder (no fallback to other sources). Exception: Home's "This week's picks" skips restaurants with no photo or a dead one rather than showing the placeholder (see § This week's picks)
- This applies to: home screen hero card, discovery card face, expanded card carousel, booking confirmation screen

---

## Weekly Trigger Schedule

| Day | Time | Action |
|---|---|---|
| Monday | 6pm | Push: "Pick your weekend restaurants" |
| Tuesday | 6pm | Re-notify if Task 1 incomplete |
| Wednesday | 6pm | Re-notify if Task 1 still incomplete |
| Thursday+ | — | No more triggers this week |

**Skip this week:** available on notification and in-app banner — suppresses further triggers until next Monday.

**Resume anytime:** home screen always shows "Pick this weekend's restaurants" Mon–Sun, allowing the user to start or continue Task 1 at any time.

**Use anytime:** even if the user has picked and booked a restaurant for the weekend. Still allow the user to use the functionality during any time of the day.

---

## Unified restaurant model

Every restaurant — whether sourced from XHS, Yelp, Eater, or the user's own list — uses one `Restaurant` shape with three mandatory fields: `id: UUID`, `restaurantName: String`, `googleMapsLink: URL`. The Google Maps link is the backbone: it's the key Places API uses to fetch the photo, address, hours, coordinates, and `websiteUri` (the Stage-1 booking fallback — Places has no reservation deep-link). A record without both `restaurantName` and `googleMapsLink` cannot be saved.

**Rating + social signals** (populated during Places enrichment, all nullable):
- `googleRating: Double?` and `googleUserRatingCount: Int?` — Google Maps overall rating (e.g. 4.7) plus the review count backing it. Read from Places `rating` + `userRatingCount`. `userRatingCount` matters because "5.0★ (3 reviews)" is not the same signal as "4.6★ (2k reviews)".
- `instagramUrl: URL?` — best-effort Instagram profile URL extracted from the restaurant's website. The enricher fetches `websiteUri` (8s timeout, 1.5MB cap), regex-matches `instagram.com/<handle>`, and rejects non-profile paths (`/p/`, `/reel/`, `/explore`, …). Failure is silent — never blocks enrichment; the field stays null.
- `priceLevel: String?` (column `price_level`) — Google Places New API `priceLevel` enum: `PRICE_LEVEL_INEXPENSIVE` / `MODERATE` / `EXPENSIVE` / `VERY_EXPENSIVE`. iOS's `WeeklyRestaurant.priceTier` maps these to the `Restaurant.priceRange` integer (1–4). **Render placement:** the `$`/`$$`/`$$$`/`$$$$` chip sits **inline with the rating row** on both the Discovery card (`RestaurantCardView` title line: `★ 4.7 (1.2k) · $$$`) and the restaurant detail page (`RestaurantDetailView.ratingBadge`, same shape). Null when Places didn't classify the listing — the chip just doesn't render, and the rating row degrades cleanly. The newer numeric `priceRange` field (with `startPrice`/`endPrice` money objects) is **not** persisted today; it's much sparser than `priceLevel` and the simple-tier UI doesn't need it.

See § Full Data Model for the full field list.

---

## Custom Restaurant List

### Input methods

**1. Share sheet (from other apps):**
User shares a Google Maps, Yelp, or Xiaohongshu link → WhereToEat appears as a share destination → import flow opens automatically.

**2. Paste-a-link (in-app):**
"+" button → "Add restaurant" → paste a URL. Supported: Google Maps, Yelp, Xiaohongshu links only.

### Parsing per source

| Source | Detected by | Auto-extracted |
|---|---|---|
| Google Maps | `maps.app.goo.gl`, `goo.gl/maps`, `maps.google.com` | `restaurantName` ✅, `googleMapsLink` ✅ — both mandatory fields resolved immediately |
| Yelp | `yelp.com/biz/` | `restaurantName` ✅ from Yelp API; `googleMapsLink` ⚠️ must be searched via Places API by name; also store: `yelpRating`, `yelpReviewCount`, `price`, `categories`, `phone` |
| Xiaohongshu | `xiaohongshu.com`, `xhslink.com` | **Backend-powered** via `POST /api/restaurants/import-xhs`. Extracts ALL restaurants from the post via LLM. Each enriched with Google Places (maps link, photos, address) + Resy/OpenTable booking URLs. Returns multiple restaurants; user selects which to add. |

### XHS link import — async flow (revised 2026-04-28)

The original flow blocked the user on a single, monolithic backend call (read post → LLM extract → Places enrich → Resy/OT lookup). On a fresh post that's ~10–30s; on a post the database has already seen, every byte of that work is wasted. The revised flow splits into a **fast synchronous path** (DB cache + light parse) and an **async background job** so the user is never blocked by enrichment they don't need.

#### Three cases, one entrypoint

**Case 2 — link is already in the DB.**
The post URL is in `xhs_sources` (we've seen it before, either via the weekly pipeline or a prior user import). Look up every `restaurant_id` joined to that post and add them to the user's list **synchronously, in the same response**. No LLM, no Places, no waiting. This is the common case for shared NYC food posts.

**Case 3a — link is new, but the restaurant already exists in `xhs_restaurants`.**
The post is new, but after a light extract (just enough to identify which canonical restaurants it references) we find them by `google_place_id`. Insert a fresh `xhs_sources` row for each match, bump `mention_count` + `total_likes`, return restaurant ids. The restaurant lands in the user's list quickly (single Places search per name, no full enrichment).

**Case 3b — link is new and at least one restaurant is new.**
Full pipeline: LLM extract → Places enrich → photo mirror → Resy/OT venue lookup → upsert into `xhs_restaurants` and `xhs_sources`. Slow, but the user already moved on.

#### Endpoint shape (one route, two verbs — stays under the 12-function cap)

`POST /api/restaurants/import-xhs` → returns immediately with one of:

```jsonc
// Case 2: full hit
{
  "status": "ready",
  "restaurants": [ /* hydrated weekly-restaurant rows */ ]
}

// Case 3a / 3b: kicked off a background job
{
  "status": "pending",
  "job_id": "imp_…",
  "note_title": "纽约之行的主线任务…",   // null until the read-note step lands
  "restaurants_known": [ /* any restaurants we matched in the synchronous slice */ ],
  "expected_total": 4                   // best-effort guess once we've parsed the post
}
```

`GET /api/restaurants/import-xhs?job_id=imp_…` → polls a single job:

```jsonc
{
  "status": "reading | extracting | matching | enriching | done | failed",
  "resolved": [ /* restaurants resolved so far, appended as we go */ ],
  "pending_count": 2,
  "error": null
}
```

Both verbs share the same handler file so we don't add another deployed function. The synchronous slice is bounded to <2s — it must fit in the iOS paste interaction.

#### Job state machine

```
queued → reading → extracting → matching → enriching → done
                                       └────► failed
```

Persisted in a new `import_jobs` table:

```sql
CREATE TABLE import_jobs (
  id              TEXT PRIMARY KEY,         -- imp_<ulid>
  user_id         TEXT NOT NULL,
  source_url      TEXT NOT NULL,            -- normalized xiaohongshu.com/explore/<id>
  note_id         TEXT,                     -- 24-hex, populated after URL resolution
  note_title      TEXT,                     -- best-effort, populated after readNote
  status          TEXT NOT NULL,            -- queued|reading|extracting|matching|enriching|done|failed
  resolved_ids    TEXT NOT NULL DEFAULT '[]',-- JSON array of restaurant ids the job has produced
  expected_total  INTEGER,                  -- known after extracting; null before
  error           TEXT,                     -- one-line message; null on success
  created_at      TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at      TEXT NOT NULL DEFAULT (datetime('now'))
);
CREATE INDEX idx_import_jobs_user_status ON import_jobs(user_id, status);
```

`resolved_ids` is appended-to as each restaurant is resolved, so the client sees restaurants stream in (3a hits land within seconds; 3b hits trickle in over the full enrichment window).

#### Background execution

The handler returns the synchronous response, then keeps the function alive via `event.waitUntil(processJob(jobId))`. Inside `processJob`:

1. **read** — `readNote()` (CLI locally, HTTP fallback on Vercel). Update `note_title`, set `status = 'extracting'`. On captcha/auth failure → `status = 'failed'`, `error = 'xhs_blocked'`.
2. **extract** — DeepSeek-V4-Pro batch → array of `{ name, address?, recommendation }` plus a per-post `hasComplaint` flag. If `hasComplaint=true` the entire post is dropped (zero restaurants emitted) — see § Negative-post filter. Set `expected_total`, `status = 'matching'`.
3. **match** — for each name: Places search → look up `xhs_restaurants` by `google_place_id`. Hits → straight to step 5. Misses → step 4.
4. **enrich** (only for misses) — full `placesEnricher.enrichRestaurant` + Resy/OpenTable lookup + `@vercel/blob` photo mirror. Insert into `xhs_restaurants`.
5. **link** — `INSERT … ON CONFLICT (restaurant_id, post_url) DO NOTHING` into `xhs_sources` for every resolved restaurant; append id to `resolved_ids`; bump `mention_count` + `total_likes` on the canonical row.
6. Mark `status = 'done'` once every extracted restaurant is resolved or `'failed'` if Places couldn't ground any of them.

Steps 3–5 run per-restaurant, not as one transaction, so partial progress is observable. The total wall-clock budget is `maxDuration: 300` (Pro / Fluid Compute) — generous enough for the worst case (5 new restaurants × 8s of enrichment each).

If Vercel doesn't keep the function alive long enough on the current plan, the fallback is a sweeper: a 1-minute cron picks up `status IN ('queued','reading','extracting','matching','enriching')` rows whose `updated_at` is >60s old and re-enters `processJob`. Idempotent because every step writes its own checkpoint.

#### iOS client behavior

Paste flow (`AddRestaurantView` → `XHSImportService`):

1. User pastes a link, taps "Import". Sheet **dismisses immediately** (no spinner gating the modal).
2. The service POSTs to `/api/restaurants/import-xhs` and switches on the response:
   - `status: "ready"` → write the returned restaurants into `CustomListViewModel`, fire a toast `"Added N restaurants from 小红书"`. Done.
   - `status: "pending"` → store a stub in `CustomListViewModel.pendingImports[jobId]` containing `{ jobId, sourceUrl, noteTitle?, restaurantsKnown, expectedTotal }`. Any `restaurantsKnown` from the synchronous slice are written to the list right away.
3. `CustomListView` renders pending imports as a special row at the top: thumbnail = 小红书 glyph, title = `note_title ?? "Importing from 小红书…"`, subtitle = `"\(resolved.count) of \(expected_total ?? "?") restaurants ready"`, with a thin progress bar.
4. `XHSImportService` polls `GET /api/restaurants/import-xhs?job_id=…` every **3 seconds while the app is foreground**, exponential backoff to 15s after 60s, capped at 5 minutes total (10 min for backgrounded apps that just resumed). Each poll:
   - Diffs `resolved` against what's already in `CustomListViewModel` and adds the new restaurants (with the `sourceOrigin: .xhs`, recommendation pulled from the matching `xhs_sources` row).
   - On `status: "done"` → drops the pending row, fires a local notification `"N restaurants from your 小红书 post are ready 🍜"` (banner-only, no sound; suppressed if the app is foreground and My List is on screen).
   - On `status: "failed"` → drops the pending row, surfaces a toast with the `error` string (`xhs_blocked` → `"Couldn't read that post — try again in a few minutes"`; everything else → `"Import failed — tap to retry"`).
5. Pending imports persist in `UserDefaults` so a kill-and-relaunch keeps polling. iOS rehydrates the polling loop on app launch for any job younger than 1 hour.

#### State + storage rules

- **My List storage stays `UserDefaults`** for resolved restaurants. The `import_jobs` table is purely a backend coordination ledger; the iOS list of *resolved* restaurants is the same shape it is today.
- **Pending stubs** are `UserDefaults`-backed but distinct from the resolved list — they don't show in `📍 N saved` counts, don't appear in Discovery, and don't get filtered by the discovery-source preference.
- **Deduplication**: case 2 short-circuits before `xhs_sources` is touched. Case 3a relies on the unique `(restaurant_id, post_url)` index to swallow re-imports. The iOS layer checks `CustomListViewModel.contains(googlePlaceId:)` before adding so a hit on case 2 never creates a duplicate row in the user's list.
- **Multi-restaurant posts** still resolve to multiple cards (the LLM extract returns N restaurants), one per match — the client adds them all in one go without a selection sheet. The old `XHSImportPreviewView` checkmark UI is **removed**: the new flow defaults to "import everything in this post" because that matches what users actually want and the cost of an extra row is near zero.
- **Retry** on a failed job: tap the failed pending row → re-POSTs the same URL with `force=1`, which bypasses any cached partial state and starts a fresh job.

#### What this replaces

| Before | After |
|---|---|
| `import-xhs` always does the full pipeline | Cache check first; full pipeline only on cache miss |
| Sheet blocks on a 10–30s POST | Sheet dismisses in <1s |
| Selection UI on top of the result | No selection — everything in the post is imported |
| `import-xhs.ts` + Apple wait | Same handler with GET branch for status; `import_jobs` ledger |
| Errors surface as one big "Import failed" toast | Per-status toasts; transient errors retryable |

### Mandatory field validation

If either `restaurantName` or `googleMapsLink` cannot be resolved automatically, the app **must prompt the user** before saving:

- **Missing `restaurantName`:** show a text field pre-filled with the best guess (if any) → "What's the name of this restaurant?"
- **Missing `googleMapsLink`:** show a search field → "Find this restaurant on Google Maps" → in-app Google Maps search → user taps the correct result to confirm
- The restaurant **cannot be saved** until both fields are confirmed

### Deduplication

On add, check for an existing restaurant with the same `googlePlaceId`. If found, offer to merge (union notes + sourceOrigin) rather than create a duplicate.

---

## Task 1 — Discovery

### Step 0 — Weekly cuisine prompt
Before cards load: "What are you feeling this weekend?" → multi-select cuisine tags → "Show restaurants"

### Source picker

Before (or alongside) the cuisine prompt, the user can choose which discovery sources to pull from. This setting persists across sessions until changed.

| Source | Default | Notes |
|---|---|---|
| Xiaohongshu | ✅ On | Weekly pipeline; posts tagged `#纽约美食` |
| Eater | Off | RSS + HTML scrape for detected city |
| Yelp | Off | Yelp Fusion search API |

**User's own list is always included regardless of source picker.** It cannot be toggled off.

UI: a segmented toggle or checkbox group shown on the discovery setup screen. A "Sources" button in the top bar lets the user change it any time without restarting the flow.

### Restaurant sources

| Source | Method | Always shown |
|---|---|---|
| User's own list | Local DB | ✅ Yes — always first |
| Xiaohongshu | Weekly pipeline (`xhs` CLI/HTTP + Claude Haiku extraction) | When toggled on (default) |
| Resy blog | `api/_lib/resyBlogScraper.ts` — 4 category feeds, structural + LLM extraction | When toggled on |
| Eater NY | `api/_lib/eaterScraper.ts` — Atom RSS + heatmap archive, structural + LLM extraction | When toggled on |
| Yelp | Yelp Fusion search API | When toggled on |

**Deduplication:** all sources merge into one canonical `xhs_restaurants` row keyed by `googlePlaceId` (set during Places enrichment). When the same restaurant appears across multiple sources, a `xhs_sources` row is written per source mention, each with its own verbatim author quote — the card can then show "featured in Resy Hit List + Eater + Xiaohongshu" and the iOS detail view surfaces each quote with its byline.

**Author quote contract:** `xhs_sources.recommendation` stores the author's *verbatim* paragraph about the specific restaurant — not an LLM summary. Resy listicles and Eater heatmaps are extracted **structurally** (no LLM in the loop) — the quote is pulled directly from `.venue2-lead` (Resy) or `p.duet--article--standard-paragraph` (Eater). The LLM (DeepSeek-V4-Pro as of 2026-05-02; was Gemini 2.5 Flash) is only used downstream for cuisine + feature classification + sentiment.

**Negative-post filter (drop on any complaint).** Every XHS post passes through `classifyComplaint()` before its restaurants are admitted. The classifier is target-aware: a post that praises restaurant A and trashes restaurant B drops only the (B, post) source row — the (A, post) link survives. Aggressive: any criticism, mixed review, lukewarm endorsement ("just okay", "fine"), warning ("avoid"), or "X not as good as Y" (where target is X) → drop. Pure-positive only → keep. Failure mode is fail-closed (LLM error → drop). Same rule applies to:
- The weekly pipeline (`scripts/test-pipeline.ts`) via `extractRestaurantData()`'s `hasComplaint` field
- Per-restaurant top-up runs (`npm run topup-asian`)
- One-shot backfill (`npm run scrub-negative`) which deletes pre-existing negative source rows on both SQLite and Neon

This rule was introduced 2026-05-02 after a Shiki Omakase post (`人均两百的omakase，创作者表示以后再也不会去`) was found in the deck.

**Ranking:**
1. User's own list (always surfaced first)
2. Combined source score: `mention_count × 10 + Σ(likes × recency_weight)` — mention count is cross-source now (an Eater-only restaurant has `mention_count=1`; an XHS+Resy+Eater restaurant has `mention_count=3`).
3. Yelp rating × review count when selected

**Source-specific notes:**
- **Resy blog** — every mentioned restaurant is *by definition* bookable on Resy, and the post body contains `resy.com/cities/new-york-ny/venues/{slug}?venueId={id}` anchors. The scraper parses those anchors directly to populate `resy_venue_id` + `resy_booking_url`, skipping the `_lib/resy.ts::findVenue` API call for these entries.
- **Eater NY** — general editorial coverage with no booking link attached. After Places enrichment, the pipeline runs `findVenue(name, lat, lng)` opportunistically to see if the place happens to be on Resy.
- **Pipeline placement** — both new scrapers run in the *local-only* pipeline (same constraint as the XHS scrape; Vercel functions can't shell out and are capped at 60s). Cron / launchd on the Mac triggers it.

**Pagination + cross-source coverage (live as of 2026-04-28).** `scripts/ingest-multi-source.ts --paginate` walks Resy `/city/new-york/` (NYC-only — the other 3 categories are city-mixed national feeds, gated behind `--all-categories`) and the Eater `/maps` index. The full crawl writes to local SQLite and is then synced to Neon via `npm run push-data`. Most recent run produced **592 canonical restaurants** in `xhs_restaurants` (was 291 — 2× growth from XHS-only baseline) and **839 source rows** (xiaohongshu 303 · resy_blog 326 · eater 210). 87 of the 386 net-new mentions are multi-source (22.5% — up from 1.7% pre-pagination), with `Lei (7)`, `Golden Diner (6)`, `The Four Horsemen (6)` topping the cross-source list. Classification uses `classifyMentionsBatch` (10 mentions per Gemini call, ~7.5× faster than per-mention) — 54 batches for 536 mentions ran in 8 min with zero schema rejections. The `mention_count` JSON field on the iOS card model now reads cross-source and the Discovery accent capsule (`Featured in Eater + Resy`, `3 mentions on 小红书`, …) lands on a meaningful share of the deck.

### User's own list — skip option

For restaurants in the user's own list, each card has an additional action: **"Skip for 1 month"**.

- Tapping "Skip for 1 month" hides the restaurant from the deck until 30 days from today
- The restaurant remains in the user's list (not deleted); it just won't surface in discovery
- Visible in the list view as "Snoozed until [date]" with an option to un-snooze early
- Separate from the global dislike/block actions which apply to all sources

### Card enrichment (per restaurant)

| Data | Source |
|---|---|
| Name, address, hours, coordinates | Google Places API |
| Photos | **Google Places API only** (see Photo Policy) |
| Rating + review snippets | Google Places + Yelp Fusion |
| Xiaohongshu post excerpts | Scraped posts referencing this restaurant |
| Booking link | Google Places `websiteUri` (no dedicated reservation deep-link in Places API; `reservable` flag only) |
| Dietary / cuisine match indicator | Matched against user profile |
| Source badge | "小红书" / "Eater" / "Yelp" / "My List" |

### Card UI

- **Card face:** hero photo, name, cuisine tags, neighborhood, price range, dietary match indicator, source badge, **cross-source accent label** (when it earns one — see below)
- **Expanded (tap):** photo carousel, map pin, full address + hours, rating summary, 3 review snippets (source-labeled), Xiaohongshu excerpts, all source links
- **Actions on each card:**
  - **Swipe right / Like** → go to Task 2 (booking)
  - **Swipe left / Dislike** → next card; restaurant resurfaces next week by default
  - **Bookmark** (yellow `bookmark.fill` SF Symbol button below the card stack) → restaurant saved to user's own list; the bookmark scales to 1.4× then back via spring animation, a `"saved! 🔖"` toast appears for 1.8s, the card remains in the deck for this session.
  - **Long-press → "Block for 4 weeks"** → restaurant hidden for 4 weeks from today
  - **"Skip for 1 month"** (own-list cards only) → snooze for 30 days
- **Deck exhausted** → "No more restaurants. Expand radius?" or shortcut to add custom restaurant

### Cross-source accent label

A small dark capsule next to the source badge surfaces editor-pick signals without dominating the card. The label is computed from `restaurant.xhsSources` at render time:

1. **XHS-only, count ≥ 3** — `"Mentioned 3+ times on 小红书"`. We deliberately cap the displayed count at `3+` rather than spelling out the exact number — it reads as a "lots of buzz" signal instead of a precise tally, and keeps the capsule legible across long-tail counts.
2. **XHS-only, count == 2** — `"Mentioned 2 times on 小红书"`. The exact number still reads cleanly at this size.
3. **Multi-source** — `"Mentioned on <names>"` joining the distinct source short-names alphabetically (`"Mentioned on 小红书 and Resy"`, `"Mentioned on 小红书, Eater, and Resy"`).
4. **Non-XHS only** — `"Featured in <name>"` (e.g. `"Featured in Eater"`).
5. **Otherwise** — no label. Single-source single-mention cards stay clean.

The detail view's source-stack header (`sourcesHeaderLabel`) mirrors these exact rules so card and detail page never disagree.

### Swipe / action history rules

| Action | Effect |
|---|---|
| Swipe left (dislike) | Hidden this week; reappears next week |
| Block | Hidden for 4 weeks from today (server-side + local) |
| Swipe right (like) → booked | Hidden for 4 weeks post-booking (via `user_reservations`) |
| Swipe right (like) → not booked | Reappears at top of deck next week |
| Any swipe (left / right / block / skip) | Card added to today's seen set → won't re-deal in the same calendar day |
| Bookmark | Added to user's own list; card stays in current deck |
| Skip for 1 month (own list only) | Hidden for 30 days; restaurant stays in list |

### Deck filter sources

`DiscoveryViewModel.buildDeck` combines four signals and drops any card whose id matches:

1. **`user_reservations`** (server) — every restaurant the signed-in user has ever reserved. Queried on `loadCards` via `ReservationService.fetchReservedRestaurantIds()`. No TTL column — the natural `datetime` field is the expiry signal; if you revisit the same deck in a year the reservation history still protects you from re-seeing a place.
2. **`user_blocked_restaurants`** (server) — explicit blocks with an optional `blocked_until TIMESTAMPTZ`. iOS sets `blocked_until = now() + 28 days` when the user taps "Block" (matches the existing "Block for 4 weeks" UI copy). A future long-press "block forever" path can pass `null`. Active-blocks query is `WHERE blocked_until IS NULL OR blocked_until > now()`.
3. **`SeenService` (iOS `UserDefaults`)** — per-day set of restaurant ids already dealt in this device's current session. Key format `seen_yyyy-MM-dd`; older keys lazy-GC'd on next read. Per-device (not cross-device); acceptable tradeoff for a personal-use app. `DiscoveryViewModel.advance()` is the single funnel that stamps the leaving card.
4. **`WeeklySession.swipedCards` (iOS `UserDefaults`)** — existing per-week swipe history. Covers the "dislike reappears next week" and "bookmark stays in deck" rules above.
5. **`UserProfile.discoverySources`** (iOS `UserDefaults`) — the set of `xhs_sources.source_type` values the user has opted into in Settings → Recommendation Sources. A restaurant is in the deck iff it has ≥1 source row whose type is in the set; restaurants with an empty `sources` array fall back to `xiaohongshu` (legacy default). Custom-list restaurants bypass this filter entirely — the user added them on purpose. Default set: all three known sources (`xiaohongshu`, `eater`, `resy_blog`); same filter is applied in `HomeViewModel.homePicks`. Disabling every source empties the feed by design — Settings shows a footer warning when the set is empty.

**Timing of the server signals (1–2), since 2026-11-26:** the deck does not wait for them. `loadCards` builds it right away from the last ids the server returned (`ReservationService.lastKnownReservedIds` / `lastKnownBlockedIds`, persisted in `UserDefaults` per user id). When the fresh answers arrive, `applyRemoteFilters` drops newly reserved or blocked restaurants from the cards the user hasn't reached yet. The card on screen and the already-swiped cards stay as they are. A restaurant un-reserved or un-blocked elsewhere returns on the next `loadCards`. If either request fails, the last-known set is used instead of an empty one.

**Photo prefetch:** `ImageCache.prefetch` warms the photo cache for the top 25 restaurants when the weekly deck loads, the 3 Home picks, and the current + next 3 Discovery cards. A card that appears while its photo is being prefetched waits on that download rather than starting a second one. The weekly cache's warm tier is 72h; see `DESIGN-CACHING.md` § Freshness model.

### Xiaohongshu deep-link

When a card shows a 小红书 "Creator says" quote, tapping it calls `XhsURLOpener.open(postURL)`:

- Extracts the 24-hex `noteId` from the stored `xiaohongshu.com/explore/{noteId}` URL.
- Tries the custom scheme `xhsdiscover://item/{noteId}` via `UIApplication.open(_:completionHandler:)`.
- On `success == false` (no app handles the scheme), falls back to opening the HTTPS URL in Safari.
- No `LSApplicationQueriesSchemes` entry needed — the completion-handler fallback covers it without declaring the scheme.

This works both on the Discovery swipe card (`RestaurantCardView`) and the expanded `RestaurantDetailView`. The duplicate "Xiaohongshu" row under the detail view's "Sources" section is hidden — the tap-to-open quote is now the single entry point.

---

## Task 2 — Reservation

### Philosophy

**Stage 1 (current):** Browser-based booking only. The reservation screen picks a destination in this order — **Resy booking URL → OpenTable profile URL → Google Places `websiteUri`** — and opens it in `SFSafariViewController`. The user completes the booking on the platform's own page. A second button opens the restaurant's Google Maps page for directions and additional info.

**Stage 2 (future):** Direct API booking via Resy or OpenTable — no browser required.

### Provider resolution & backfill

Booking URLs live on the restaurant row itself (`resy_booking_url`, `opentable_booking_url`). They are populated by two background scripts — one per provider — and the resolution rule is **Resy-first**:

1. **Resy backfill** (`backend/scripts/backfill-resy.ts`) — runs first; fills `resy_venue_id` + `resy_booking_url` where a venue match exists.
2. **OpenTable backfill** (`backend/scripts/backfill-opentable.ts`) — runs only on rows that still have `resy_booking_url IS NULL`. Drives opentable.com's homepage autocomplete in a persistent headed Chromium (the HTTP `/dapi/*` endpoints are Akamai-blocked; see `api/_lib/opentableSearch.ts`). For each match it calls `verifyBookable(rid)` — navigates to `/restaurant/profile/<rid>` and rejects the match if the profile sidebar reads *"Not available on OpenTable / not on the OpenTable booking network"*. Only verified-bookable rows are persisted.
3. **OpenTable re-verification** (`backend/scripts/verify-opentable.ts`) — re-runs `verifyBookable` against every row already carrying an OT URL and clears stale ones. Safe to re-run periodically.

The matcher in `api/_lib/opentableSearch.ts` strips generic tokens (`restaurant`, `the`, `nyc`, …), requires the first core token to align, and hard-filters candidates by exact OT metro (`"New York City"`) to avoid cross-metro false positives like Red Bank NJ or Rochester NY. See that module's JSDoc for the full recipe.

Stage 1 approach:
- Works for any restaurant regardless of which reservation platform they use
- Requires zero reservation API credentials
- Handles deposits, captchas, and login natively in the browser
- Stays robust even as reservation platforms change their APIs

### Flow (Stage 1 — current implementation)

1. **Unified browse + booking surface** (`RestaurantDetailView`):
   - Replaces the old split between a "detail" view and a dedicated `AvailabilityView.preBrowserView`. A single sheet handles everything from first glance to booking handoff.
   - Opens from three places: swipe-right on a deck card, tap-on-card in the deck, tap-on-card on a Home "This week's picks" slot, or tap-on-row in My List.
   - Owns the `ReservationViewModel` as an `@StateObject` — the state machine lives in this view.
   - **Content (scrolling)**: photo carousel (300pt tall) → name + bookmark button → cuisine / price tags → address + multi-source quote stack (XHS + Eater + Resy; see "Source quotes" below) + **inline "Open in Google Maps"** card + **inline interactive Apple Map** (pinch / pan / zoom enabled; floating top-right `arrow.up.right.square.fill` button hands off to native Apple Maps with the restaurant pre-pinned via `MKMapItem`; camera re-centers on `onAppear` so previous pan/zoom doesn't leak across restaurants) → reviews → sources (non-XHS link list).
   - **Bookmark** (outline / filled yellow) next to the name — tap always toggles add/remove against `CustomListViewModel` in-place; on save, also `SeenService.markSeen(id)` so the card won't re-deal in the deck today. **Never dismisses the sheet**; user stays on the page.
   - **Top overlay**: close `X` (top-left) and a `…` menu (top-right, swipe context only) with "Block for 4 weeks".
   - **Bottom bar** (safe-area inset, ultra-thin material):
     - Swipe-deck context (`onLike` + `onDislike` wired): **Pass** + **Book this one** row.
     - Standalone context: single full-width **Book this one** CTA (falls back to "Go to Website" when no `reservationSource`).
     - `reservationSource` comes from the `/weekly` booking links in priority order: `resyBookingUrl` → `opentableBookingUrl` → `tockBookingUrl` (Tock added 2026-11-26). `WeeklyRestaurant.isBookable` (any of the three) drives "Show only reservable", Home's per-row filter, and the city-level "has bookable rows" check.
     - Open in Google Maps and Open in Xiaohongshu are **not** in the bottom bar — Maps lives inline under the XHS quote, Xiaohongshu is reached by tapping the quote itself.
   - **Source quotes** (multi-source review stack): each `xhs_sources` row that mentioned this restaurant renders as its own quote card with a platform-coloured badge (`小红书` red / `Eater` orange / `Resy` red), the verbatim recommendation, and an `author · sourceTitle` byline when present. **Order:** 小红书 rows first, sorted by **word count desc** so the most substantive review sits on top (`max(whitespace-token-count, character-count)` — handles Chinese as well as English); non-XHS rows follow in the backend's likes-desc order. Collapsed to **3 rows by default**, with a `See all N reviews` button revealing the rest (and a `Show less` to re-collapse). Tap on a quote opens the post — XHS rows go through `XhsURLOpener` (deep-link → Safari fallback), Eater / Resy rows open in Safari directly. The header above the stack mirrors the swipe-card accent rule (e.g. `"Mentioned 3+ times on 小红书"`, `"Mentioned on 小红书 and Resy"`, `"Featured in Eater"`); single-source single-quote cards skip the header for visual quiet.

2. **Browser presentation** (`SafariPresenter`):
   - **Not** a SwiftUI `.fullScreenCover` or `.sheet`. A UIKit-direct presenter finds the topmost `UIViewController` and calls `present(_:animated:)` on `SFSafariViewController` with `modalPresentationStyle = .fullScreen`.
   - Rationale (hard lesson learned in-flight): presenting Safari from *inside* the detail sheet caused iOS to cascade-dismiss the outer sheet on Safari close, wiping the `ConfirmBookingForm`. Going direct through UIKit keeps the SwiftUI modal stack untouched.
   - The user completes booking on the restaurant's own site. When Safari's Done button fires `safariViewControllerDidFinish`, the delegate calls `reservationVM.handleBrowserDismissed()`, which transitions `ReservationFlowState → .confirming`.

3. **Confirm booking** (`ConfirmBookingForm`, state `.confirming`):
   - One unified screen — no Yes/No prompt. Presented as a `.sheet` from `RestaurantDetailView` when the VM state is `.confirming`.
   - Prefilled fields: restaurant name (header), `DatePicker` for date + time (default = next Saturday 7:30 PM), `Stepper` for party size (default from `UserProfile`).
   - "Save booking" (green) calls `viewModel.saveManualBooking(datetime:partySize:)`; "I didn't end up booking" resets state to `.preBrowser` (no save).
   - `interactiveDismissDisabled` is on while the form is open so a stray swipe won't wipe the user's input.
   - Screenshot analysis / Gemini Vision is **not used**. The user enters the booking manually because platform-specific confirmation pages are too heterogeneous to reliably parse.

4. **Save path** (`ReservationViewModel.saveManualBooking`):
   - Build a `Reservation` with `platform = .other`, `status = .confirmed`, `confirmationCode = "—"`.
   - `NotificationService.scheduleReservationReminder` → UNUserNotification 24h before `datetime`, stash `reminderNotificationId`.
   - EventKit: request write-only access, add a 2-hour calendar event at `reservation.datetime`, stash `calendarEventId`.
   - Local cache: append to current `WeeklySession` via `session.addReservation(reservation)` and `session.save()` (UserDefaults, keyed by week-of-Monday).
   - **Backend push** (fire-and-forget): `ReservationService.pushReservation(reservation)` → `POST /api/user/reservations` with the device's `X-User-Id`. Silent failure is acceptable — local save already succeeded.
   - Broadcast `.weeklySessionUpdated` via `NotificationCenter` so Home + My Bookings refresh.
   - Transition to `.success(reservation)`.

5. **Success screen** (`ReservationSuccessView`):
   - Presented as a `.fullScreenCover` from `RestaurantDetailView` when the VM state is `.success(reservation)`.
   - **Animation:** green `checkmark.circle.fill` scales from 0.3 → 1.0 with spring response 0.5 / damping 0.6. Content beneath slides up with offset 40 → 0 + opacity 0 → 1, delayed 0.25s. Confetti burst launches at 0.3s — 40 circles of varied colors drift down with `easeOut 1.5s`.
   - **Copy:** headline `"You're all set!"` (large title, bold), subline `"for your reservation at {name} on {EEE, MMM d 'at' h:mm a}"` with the name and formatted date bolded.
   - Detail card below: calendar row (full date + time), party row, address row.
   - Reminder note: `"A reminder has been set for the day before."`
   - "Done" resets state to `.preBrowser` and dismisses the detail sheet, returning to Home with the fresh reservation already visible.

### Fallback paths

| Scenario | Behavior |
|---|---|
| `effectiveBookingUrl` nil (no website + no Google Maps link) | "Book Now" button is disabled and greyed. |
| Safari self-dismisses before user books | User still lands on `ConfirmBookingForm`; they can tap "I didn't end up booking" to bail. |
| Backend push fails | Local reservation survives (source of truth is local); next `syncFromServer` attempt will retry but we don't block on it. |
| User wants a different time | Close Safari → ConfirmBookingForm → "I didn't end up booking" returns to deck. |

**"Back to restaurants" behavior:** closing the pre-browser screen before tapping "Book Now" is a no-op — no reservation is saved, the restaurant isn't marked in any way.

### My Bookings list — swipe actions

`BookingsListView` groups reservations into Upcoming / Past. Each row supports two swipes:

- **Swipe right (leading edge) → Cancel.** Red trash action. Opens a confirmation alert: `"Remove this reservation?"` with body `"{name} on {day} at {time} will be cancelled."`. For Resy/OpenTable bookings an extra sentence is appended: `"You might still need to cancel the reservation on {Resy|OpenTable} to avoid cancellation fee."` (We only clear the local + server-mirror record; the third-party platform enforces its own policy and we can't call their cancel API.) Buttons are "Remove" (destructive) / "Keep" (cancel). `allowsFullSwipe: false` so a careless full-swipe can't bypass confirm.
- **Swipe left (trailing edge) → Save to list.** Accent-tinted bookmark action. Builds a minimal `Restaurant` from the reservation's `restaurantId`, name, photo, and platform (as `ReservationSource`) and calls `CustomListViewModel.addFromDiscovery`. Idempotent by id — re-saving shows an "Already in your list" toast; new saves show "Saved to your list". `allowsFullSwipe: true`. Saved rows are intentionally sparse (no coords/address/cuisine) because the reservation payload doesn't carry them.

---

## Task 3 — Reminder

- **Trigger:** local push notification 24 hours before reservation time
- **Content:** "[Restaurant] tomorrow at [time] — [party size] people · [neighborhood]"
- **Actions:**
  - "Directions" → Apple Maps
  - "View Booking" → in-app confirmation screen
  - "Cancel" → opens the restaurant's booking website in browser so user can cancel directly; shows phone number as fallback

---

## Settings screen

Reachable from the Home toolbar's gear icon. Form sections in order:

1. **Your name** — manual `displayName` override on `UserProfile`. Used by Home's `"Good afternoon, {name}"` greeting until Apple Sign-In takes over.
2. **City** — "Current location" (follow GPS) plus one row per DB city (New York, Bay Area, Los Angeles), check on the current one. Drives Home, Pick and Find (see § City picker). Replaced the free-form "Change city" search on 2026-11-27; a legacy override shows with Clear.
2a. **Appearance** — segmented Light / Dark / Match system, stored in `UserDefaults["app_appearance"]`, **default Light**. Applied by setting `overrideUserInterfaceStyle` on every window (`AppAppearance.apply()` from `RootView`), so UIKit presentations like `SFSafariViewController` follow too.
3. **Dietary Preferences** — toggle chips against `DietaryTag`. "No restrictions" is mutually exclusive with the rest.
4. **Reservations** — default party-size stepper + "Only show bookable restaurants" toggle.
5. **Recommendation Sources** — per-source toggles for `xiaohongshu` / `eater` / `resy_blog`; persisted on `UserProfile.discoverySources` (drives both Home picks and the Discovery deck — see § Deck filter sources).
6. **Display** — "Show Google ratings" toggle (when off, ratings hide from cards + detail).
7. **Account** — when signed in, shows provider + name + a destructive Sign Out button (resets the Keychain UUID, re-prompts the login gate). When anonymous, shows a "Sign in with Apple or Google" shortcut that re-opens the login gate. Either way, a destructive **Delete Account** row follows (shown in both states — Apple Guideline 5.1.1(v) requires the deletion path to be reachable regardless of how a reviewer signs in). Behind a `.confirmationDialog` ("This permanently deletes your reservations, saved list, and blocked restaurants from our servers. This can't be undone."), it calls `AuthService.deleteAccount()`, which hits `DELETE /api/user/ensure` (deletes `user_reservations` / `user_favorites` / `user_blocked_restaurants` / `users` rows for the current `X-User-Id`, anonymous or verified) and then runs the same local reset as Sign Out on success.
8. **Send Feedback** — dedicated row that pushes `FeedbackView` (multiline `TextEditor` + optional reply-to email field prefilled from `UserDefaults["auth.email"]`). Submits to `POST /api/feedback`, which sends an email to `prompt.and.ship@gmail.com` via Resend with the `users.email` row as the `reply_to` fallback. Body also carries `appVersion` / `deviceModel` / `iosVersion` for triage.
9. **About** — version (`CFBundleShortVersionString`).

---

## Technical Architecture

### iOS App Stack
- **Language:** Swift
- **UI:** SwiftUI (deployment target iOS 17.0)
- **Local storage:**
  - `UserDefaults` — `WeeklySession` (keyed per week-of-Monday) with embedded reservations, user profile, swipe history, My List.
  - `Keychain` — anonymous device user id (`com.wheretoeat.identity` / `anonymous-user-id`, accessibility `AfterFirstUnlock`). See User Identity & Per-User Data.
  - Core Data is scaffolded (`PersistenceController`) but not used for the reservation flow in Stage 1.
- **Networking:** async/await + `URLSession` via `APIClient`. Every request carries `X-User-Id` automatically.
- **Booking:** `SFSafariViewController` presented UIKit-direct via `SafariPresenter` (never inside a SwiftUI sheet — see Task 2).
- **Notifications:** `UserNotifications` (local, 24h-before reservation reminder).
- **Location:** CoreLocation (when-in-use).
- **Calendar:** EventKit (write-only access, 2-hour block added on save).
- **Payments:** PassKit (Apple Pay) + Stripe iOS SDK — **deferred** until Stage 2 deposit flow.

---

### Backend

One codebase, two homes. Locally, `vercel dev` against `backend/data/wheretoeat.db` (SQLite); in production, Vercel serverless functions at `https://wheretoeat-red.vercel.app` against Neon Postgres. `api/_lib/db.ts` picks the dialect at runtime based on `process.env.VERCEL`. SQL stays dialect-portable — no `julianday` / `datetime('now')` / Postgres-only `now()` inside queries; compute timestamps in JS and pass as parameters. INTEGER booleans and `ON CONFLICT (col) DO UPDATE/DO NOTHING` work on both.

**Storage.**
- Neon Postgres — connection string auto-injected as `WHERE_TO_EAT_DATABASE_URL`, with fallbacks through `DATABASE_URL` / `WHERE_TO_EAT_POSTGRES_URL`.
- Vercel Blob public store `restaurant_photos_public` — hero photos uploaded once per restaurant, served off the Vercel CDN. Keeps the Places API key off the iOS image path and bypasses the Places photo-quota on every load.

**iOS base URL.** Defaults to the prod Vercel URL. For active local backend dev, set `dev_api_base_url` in `UserDefaults` (or `API_BASE_URL` in Info.plist) to the Mac's LAN IP / ngrok / `localhost:3000`. A physical iPhone resolves `localhost` to its own loopback, so direct localhost only works in the iOS simulator.

**XHS ingest (2026-11-26 model — browser).** The `xhs` CLI no longer works from the owner's US IP: xiaohongshu.com 302s to rednote.com, and rednote sessions are rejected by the CLI's xiaohongshu API. Scraping now drives a long-lived, logged-in Chrome over CDP (`backend/api/_lib/xhsBrowser.ts`, `backend/scripts/xhs-browser-ingest.ts`). Per city it searches a keyword list with the site's own **最多点赞 + 半年内** filters (most liked, last 6 months), keeps posts with ≥50 likes, reads the top N notes (raw JSON cached in `backend/data/xhs-raw/notes/`), and feeds `posts-<city>.json` to `scripts/test-pipeline.ts` via `POSTS_FILE` + `CITY`. The pipeline upsert now writes **every** source post with its own likes (up to 5 per restaurant), bumps `mention_count`/`total_likes` only by sources actually added (re-runs are idempotent), moves `post_created_at` forward to the newest post, and fills `features`, rating, Instagram, coordinates and `price_level` on insert (and on existing rows where they're empty). Runbook: `backend/CLAUDE.md § XHS browser ingest`.

**Booking CTA (2026-11-26).** The detail view's Book button goes to the reservation platform (Resy / OpenTable / Tock) when there is one ("Book this one"). Otherwise it goes to the restaurant's own website ("🌐 Book on website"; Google / Apple Maps links don't count). Restaurants with neither get no button. Both paths run the same Safari → Confirm form → saved-reservation flow; website bookings save with platform `other`. "Only show bookable restaurants" still means a Resy / OpenTable / Tock link.

**Sources per restaurant (2026-11-26).** Up to **10** 小红书 posts per restaurant, ranked by popularity × freshness: `sourceScore = likes × recencyWeight(postCreatedAt)`, with weight 1.0 for posts ≤7 days old sliding linearly to 0.2 at 60+ days (same curve as deck ranking). The pipeline stores a new post when the restaurant has <10 or the post would rank in its top 10. `/api/restaurants/weekly` returns the top 10 XHS sources by score, then editorial sources (Eater / Resy). The iOS detail view shows them in server order (collapsed to 3, "See all N reviews").

**XHS pipeline (2026-04-29 model).** Runs **locally** via `bash backend/scripts/run-pipeline.sh` (which calls `scripts/test-pipeline.ts` directly), then `npm run push-data` syncs SQLite → Neon. The HTTP route `api/restaurants/pipeline/run.ts` was archived to `backend/api-archive/restaurants-pipeline/run.ts` in D22 to free a slot under the Hobby 12-function cap (currently 11/12) — the cron + `maxDuration` blocks were stripped from `vercel.json` at the same time. To re-activate on Vercel: move the file back into `api/`, restore the `crons` (`0 10 * * 1`) + `functions.maxDuration: 300` blocks, **upgrade to Pro / Fluid Compute** so the 300s cap actually applies (Hobby ignores it and times out at 60s), and re-confirm function count ≤12. Two pieces still need to work in prod:

1. **HTTP parser replaces the `xhs` CLI** when running on Vercel. `api/_lib/xhsScraper.ts::searchViaHttp` + `readNoteViaHttp` fetch `xiaohongshu.com` directly and parse the SSR `window.__INITIAL_STATE__` blob. `searchXhsPosts` and `readNote` env-branch on `VERCEL === '1'` — HTTP-first in prod, CLI-first locally, cross-fallback both ways.
2. **Cookie auth from env.** `buildXhsCookieHeader()` composes a `Cookie` from `XHS_WEB_SESSION` / `XHS_A1` / `XHS_WEBID` (copy from a signed-in browser's DevTools → Application → Cookies → `xiaohongshu.com`). Without these, anonymous XHS requests hit a login wall.

**Dev / deploy workflow.**

```
cd backend
npm run migrate        # local SQLite schema (idempotent)
npm run migrate:cloud  # Neon schema (idempotent)
npm run start          # local server + pipeline via .env.local
npm run push-data      # SQLite → Neon copy (ON CONFLICT DO NOTHING)
npm run push-photos    # data/photos/*.jpg → Vercel Blob + rewrites photo_url columns
vercel --prod --yes    # deploy
```

SQLite at `backend/data/wheretoeat.db` is the dev source of truth — write/test there first, then push.

**Vercel env vars.**
- Set (production, as of 2026-05-02): `GOOGLE_PLACES_API_KEY`, `YELP_API_KEY`, `RESY_EMAIL`; Neon `WHERE_TO_EAT_DATABASE_URL` + family (auto-injected); Blob `RESTAURANT_PHOTOS_READ_WRITE_TOKEN` (auto-injected); `DEEP_SEEK_API` (DeepSeek-V4-Pro — was Gemini's `LLM_API_KEY`); optional `DEEPSEEK_MODEL` override; `CRON_SECRET`; `XHS_WEB_SESSION` / `XHS_A1` / `XHS_WEBID` (sourced from `~/.xiaohongshu-cli/cookies.json` — see memory `project_xhs_vercel_auth.md`); `APPLE_BUNDLE_IDS`. **Needed for Google Sign-In (not yet set as of 2026-11-27):** `GOOGLE_IOS_CLIENT_IDS=617615737877-0pdsb8nrjnosdhnsebn794501t1o5m52.apps.googleusercontent.com`.
- **Still missing** (only needed if endpoints below are reactivated): `LLM_MODEL` (defaults to `gemini-2.5-flash` if unset), `RESY_PASSWORD` + `ANTHROPIC_API_KEY` (only if reservation/legacy paths come back). Stripe keys — deferred until the deposit flow is restored.
- **`xsec_token` is single-use.** Each XHS share link carries a token consumed on first read; testing the deployed `import-xhs` requires a fresh token per attempt (pull via `xhs search "纽约美食" --json`). See memory `project_xhs_xsec_token_singleuse.md`.

The 8 archived routes under `backend/api-archive/` (reservations + stripe) stay excluded from the build regardless of plan.

---

### API Endpoints

#### Deployed to Vercel (11 of 12 — fits Hobby plan as of 2026-04-28)

The routes the iOS client calls today. The weekly XHS pipeline is **archived from the deployed bundle** and runs locally only — see `restaurants-pipeline/run.ts` under § Archived.

| # | Method | Route | Purpose |
|---|---|---|---|
| 1 | `GET` | `/api/restaurants/weekly?city=nyc\|bay` | Main discovery feed. Returns `ready` / `building` / `stale` envelope with the weekly restaurant deck: every `is_available_this_week = 1` row for the city that has a Google Maps link (NYC ≈ 684, bay 133 as of 2026-11-26). The city's latest completed pipeline run only decides `ready` (completed within 7 days) vs `stale`; it does not limit the rows. Rows and etag are filtered by `xhs_restaurants.city`. ETag-conditional: returns 304 on `If-None-Match` match. |
| 2 | `POST` | `/api/restaurants/import-xhs` | Parses one XHS post link → multi-restaurant preview (Gemini extraction + Places enrichment). Returns array; iOS picks which to add. |
| 3 | `PATCH` | `/api/restaurants/{id}/unavailable` | Flips `is_available_this_week = 0` after dislike / book / snooze. |
| 4 | `GET` | `/api/locations?city=nyc\|bay\|la` | City → borough (region) → neighborhood mapping for the filter chips. `bay` regions: San Francisco, East Bay, Peninsula, South Bay, North Bay (neighborhoods = SF neighborhoods / city names). `la` regions (backend config added 2026-11-27, not deployed or in the iOS picker yet): Los Angeles, San Gabriel Valley, Westside, South Bay, Orange County, Other (neighborhoods = LA-city neighborhoods / city names; "Other" = in-bounds but unmapped). |
| 5 | `POST` | `/api/user/ensure` | Upserts the device's anonymous user row from the `X-User-Id` header. |
| 6 | `GET` / `POST` | `/api/user/reservations` | List + create user reservations. |
| 7 | `DELETE` | `/api/user/reservations/{id}` | Cancel / delete one reservation (scoped to the caller's `X-User-Id`). |
| 8 | `GET` / `POST` | `/api/user/blocks` | List / add blocked restaurants. Body: `{restaurantId, blockedUntil?}` — `blockedUntil` null = block forever. GET auto-filters expired blocks. |
| 9 | `DELETE` | `/api/user/blocks/{restaurantId}` | Remove a block. |
| 10 | `POST` | `/api/auth/login` | Verifies an Apple / Google identity token via JWKS, upserts the `users` row, migrates any anonymous `user_reservations` + `user_favorites` to the verified id, returns `{userId, displayName, email, emailVerified, provider}`. |
| 11 | `POST` | `/api/feedback` | Sends user feedback to `prompt.and.ship@gmail.com` via Resend. Body: `{message, email?, appVersion?, deviceModel?, iosVersion?}`. `withUser`-wrapped — server uses `users.email` as the `reply_to` fallback when the form-supplied email is empty. Requires `RESEND_API_KEY` env var; optional `FEEDBACK_FROM` (default `WhereToEat <onboarding@resend.dev>`). |

#### Archived (preserved at `backend/api-archive/`, not in deployed bundle)

Restorable by moving back into `backend/api/` and shipping a deploy.

| Path | Why archived |
|---|---|
| `restaurants-pipeline/run.ts` | Weekly XHS pipeline. Times out under Hobby's 60s function cap (full run 5–10 min); we run it locally via `bash scripts/run-pipeline.sh` (`scripts/test-pipeline.ts`) and `npm run push-data` to Neon. To re-activate: move back to `api/restaurants/pipeline/run.ts`, restore the `crons` + `functions.maxDuration` block in `vercel.json`, upgrade to Pro for the 300s cap. |
| `places/enrich.ts` | Direct Places enrichment endpoint — no iOS caller today. |
| `scrape/eater.ts`, `scrape/xiaohongshu.ts` | Per-request scrapers — superseded by the local multi-source ingest. |
| `user/favorites/*` | Favorites endpoints ship but UI uses local storage. |
| `reservations/{resy,opentable,tock}/{search,book}.ts` | Stage 1 booking is browser-based via `SFSafariViewController` — direct-API endpoints aren't called by iOS yet. |
| `stripe/create-payment-intent.ts` | Deposit flow deferred until Stage 2 native booking lands. |

### External APIs

| API | Purpose | Stage 1 | Stage 2 |
|---|---|---|---|
| DeepSeek-V4-Pro (was Gemini 2.5 Flash through 2026-05-01) | LLM extraction + cuisine/feature classification + complaint detection | ✅ Active | ✅ Active (`DEEP_SEEK_API`, base URL `api.deepseek.com`, `thinking: { type: 'disabled' }`) |
| `xhs` CLI | XHS scraping (subprocess) | ✅ Local default | ⚠️ Fallback only (HTTP scraper preferred on Vercel) |
| Custom XHS HTTP scraper | SSR `__INITIAL_STATE__` parse + cookie auth | ✅ Fallback | ✅ Default on Vercel — see `xhsScraper.ts::searchViaHttp / readNoteViaHttp` |
| Google Places API | Enrichment: name, photos, hours | ✅ Active | ✅ Active (`GOOGLE_PLACES_API_KEY`) |
| Yelp Fusion API | Discovery + reviews | 🔑 Key needed | ✅ Active (`YELP_API_KEY`) |
| `SFSafariViewController` | In-app browser for booking | ✅ Active | ✅ Active |
| Gemini Vision | Screenshot analysis for booking confirmation | ✅ Active | ✅ Active |
| Eater | Discovery via RSS + scrape | ✅ Active | ✅ Active |
| Neon Postgres | Cloud DB | — | ✅ Provisioned via Vercel Marketplace |
| Vercel Blob | Restaurant photo hosting (public store) | — | ✅ Provisioned (`restaurant_photos_public`) |

---

## Full Data Model

```swift
// User
UserProfile
  - dietaryPreferences: [DietaryTag]   // set once
  - defaultPartySize: Int
  - locationOverride: City?            // nil = device location

// Location
DailyLocation
  - date: Date
  - coordinates: CLLocationCoordinate2D
  - resolvedCity: String

// Restaurant (unified — all sources use this schema)
Restaurant
  - id: UUID                          // mandatory
  - restaurantName: String            // mandatory
  - googleMapsLink: URL               // mandatory — backbone for photos + booking
  - googlePlaceId: String?            // resolved from googleMapsLink
  - googlePhotoUrl: URL?              // from Places API; primary photo everywhere in app
  - address: String?
  - coordinates: CLLocationCoordinate2D?
  - cuisineType: String?
  - dietaryTags: [DietaryTag]
  - priceRange: 1...4?
  - rating: Double?
  - bookingUrl: URL?                  // Places API websiteUri; no dedicated reservation deep-link exists
  - hours: [DayHours]?
  - reviewSnippets: [Review]
  - sourceOrigin: xhs | yelp | eater | custom
  - xhsRecommendation: String?        // creator's words as-is (Chinese or English); XHS-sourced only
  - yelpId: String?                   // Yelp business ID; populated when added via Yelp URL
  - yelpRating: Double?               // populated when added via Yelp URL
  - yelpReviewCount: Int?             // populated when added via Yelp URL
  - yelpPrice: String?                // "$" / "$$" / "$$$" / "$$$$"; populated when added via Yelp URL
  - phone: String?                    // from Yelp or Google Places
  - notes: String?                    // user's personal notes
  - snoozedUntil: Date?               // set by "Skip for 1 month"
  - addedAt: Date
  - enrichedAt: Date?

Review
  - platform: google | yelp | xiaohongshu
  - text: String
  - rating: Double?
  - date: Date?

// Weekly session
WeeklySession
  - weekOf: Date                       // Monday date
  - cuisinePreferences: [CuisineTag]   // set this week
  - status: pending | inProgress | completed | skipped
  - triggersSent: [Date]
  - swipedCards: [SwipeRecord]
  - reservations: [Reservation]

SwipeRecord
  - restaurantId: UUID
  - decision: liked | disliked | skipped | blocked
  - blockedUntil: Date?                // set when decision == .blocked
  - timestamp: Date

// Reservation (stored on-device in WeeklySession; mirrored to user_reservations on the backend)
Reservation
  - id: UUID
  - restaurantId: UUID
  - restaurantName: String
  - restaurantPhotoUrl: URL?
  - datetime: Date
  - partySize: Int
  - confirmationCode: String            // "—" when the user completed booking in-browser
  - platform: resy | opentable | tock | other
  - depositAmount: Decimal?             // deferred until Stage 2 deposit flow
  - depositPaid: Bool
  - stripePaymentIntentId: String?      // deferred
  - reminderNotificationId: String?
  - calendarEventId: String?
  - status: confirmed | cancelled | pending
  - createdAt: Date

// Anonymous user id (device-scoped UUID). Server-side row mirrors this plus counters.
AnonymousUser
  - id: UUID                            // Keychain, service="com.wheretoeat.identity"
  - displayName: String?                // unused until auth ships

// Favorite (storage endpoints wired; UI deferred until auth ships)
UserFavorite
  - userId: String
  - restaurantId: UUID
  - savedAt: Date
```

---

<!-- Phased Rollout section removed — historical planning. Current work lives in TASKS.md. -->



## Weekly endpoint states

`GET /api/restaurants/weekly?city=nyc` returns one of three states. The iOS client chooses its UI from the envelope.

| State | When | Client behavior |
|---|---|---|
| `ready` | `pipeline_runs.status = 'completed'` within the last 7 days | Render the card deck immediately. |
| `building` | A `running` run exists, or no run yet + one was just fired async | Show loading banner; poll every 30s until `ready`. |
| `stale` | Last completed run is > 7 days old; a new async run is fired in the background | Render the old list with a subtle "Refreshing…" banner; the next poll/launch picks up the fresh data. |

Failures: a failing run writes `status = 'failed'` + `error_message`; the endpoint treats it like no run (falls back to stale or building). Manual recovery: `bash backend/scripts/run-pipeline.sh` locally + `npm run push-data` to push to Neon. Within a single week, repeat launches hit the cached run — no re-scraping.

**Pipeline execution model (as of 2026-04-29).** The weekly scrape runs **locally only** — see `XHS pipeline (2026-04-29 model)` above for the full setup. The deployed bundle no longer carries the pipeline route or the cron entry (D22, 2026-04-28). The only XHS-touching code path that runs in prod today is `POST /api/restaurants/import-xhs` (single-link share-sheet flow), which finishes end-to-end in ~17s under the Hobby 60s cap.

---

## App Store Release

First public submission went to Apple review 2026-11-27 (App Store Connect app id `6764465411`, "WhereToEat NYC", iOS App Version 1.1, build 38). Rejected 2026-11-30 under **2.1.0 Performance: App Completeness** — Apple's automated reviewer flagged a login (Apple/Google Sign-In) with no demo account provided. Resubmitted 2026-12-10 on **build 50** (bumped from 38 at the user's request, to include everything shipped since the first submission: multi-city LA, Google Sign-In, and the Home redesign), after replying to Apple and adding a note to App Review Information confirming sign-in is optional and every feature works anonymously — "Sign-in required" was already correctly unchecked, so no demo account applies.

Rejected again 2026-12-11 under **5.1.1(v) Data Collection and Storage** — the app supports Apple/Google account creation but had no in-app account **deletion** (Sign Out only deactivates/signs out locally; Apple requires real deletion, not just deactivation, unless completion needs a confirmation step, which is allowed). Fixed 2026-12-15 by shipping a real "Delete Account" feature (see Settings § Account and `backend/api/user/ensure.ts`'s `DELETE` handler) and released as build 51. Apple's reply also asks for a screen recording on a physical device showing the delete flow, included in the App Review Information Notes field — **that recording can only be captured by the user**, not by Claude, so resubmission is pending the user supplying it.

**Deploy gap caught the same day:** the backend `DELETE` handler shipped in build 51 but was only edited locally, never deployed to Vercel — the user's first real-device attempt hit `405 Method not allowed`. Separately, Google Sign-In was independently broken (`401`, missing `GOOGLE_IOS_CLIENT_IDS` on Vercel prod — see TASKS.md P6b). Both fixed by deploying the backend and setting the env var; verified both live via direct `curl` against `/api/user/ensure` (DELETE) and `/api/auth/login` (Google) afterward.

- **Availability:** 174 of 175 countries/regions — China mainland excluded (avoids the China Security Assessment + AIGC content declaration requirements, which this app doesn't need since it isn't marketed there). Hong Kong, Macau and Taiwan remain included.
- **Pricing:** Free, all included territories.
- **Privacy Policy URL:** a Claude Artifact page (`https://claude.ai/artifact/A52JRn5K2YssEVodtRh4qS`), set to "Anyone with the link." It documents the anonymous device identifier, optional Apple/Google sign-in (name + email), coarse (city-level) location, and saved restaurants/reservations — matches the actual data flows in `IdentityService`, `AuthService`, `LocationService`, and the `user_reservations`/`user_favorites` backend tables. **If data practices change, this page needs a matching edit** (and the App Privacy section in App Store Connect needs re-publishing to match).
- **App Privacy (data nutrition label):** 5 data types declared — Coarse Location (App Functionality, not linked), Name + Email Address (App Functionality, linked — only collected on Apple/Google sign-in), Other User Content (App Functionality, linked — saved restaurants, reservation details, dietary prefs), User ID (App Functionality, linked — the anonymous `X-User-Id`). No tracking, no analytics/ad SDKs, no third-party advertising declared, since none exist in the codebase.
- **Age Rating:** 16+ globally (driven by Unrestricted Web Access — the in-app Safari handoff to Resy/OpenTable/Tock/restaurant websites — plus infrequent alcohol references in restaurant/bar recommendations). Regional variants: A16 Brazil, 15+ Korea.
- **Screenshots:** the originally-submitted set (Home, Discovery, Restaurant Detail, Find map; iPhone 15 Pro, 1179×2556) predates the Home redesign (Trending rail, I'm Feeling Lucky) and map clustering. A fresh set was captured from the iPhone 17 Pro (1206×2622 — both sizes are valid per Apple's current iPhone screenshot spec) during the 2026-12-10 resubmission, but it never got attached: uploading to the Asset Library only offers the "stand-alone asset review" path, which refuses to submit until the app has an approved version ("add an app version for the selected platform"). The 4 new files sit in `app_store_screenshots/` at the repo root (untracked — not committed) and in the Asset Library as an orphaned draft. **Once this version is approved**, attach them via that now-unlocked stand-alone flow, or bundle them into the next version update.

---

