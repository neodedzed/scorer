# Scorer — Web (v1)

# 0. Purpose of this document

`scorer.md` describes the product as a **native Android application**. That document is now the **v2 target** and should be left as it is.

This document describes the **v1 target: the same product, delivered as a web application.**

The split exists because the two documents disagree about almost nothing that matters. The product thesis, the data model, the unit system, the scoring engine, the analysis model, and the psychological-safety constraints are all platform-neutral and carry across unchanged. What changes is the *shell*: how the app is delivered, where data lives, how speech is captured, how the UI is laid out, and what the runtime can and cannot be trusted to do.

So this document is organised to be read **beside** `scorer.md`, section by section. Where a section is unchanged, it says so and points back rather than restating it. Where the web forces a different answer, it gives the web answer and explains what it costs.

## 0.1 What is identical in v1 and v2

These are the parts you should build once, correctly, and never rewrite:

* The product claim: an **alignment tracker**, not a life score (`scorer.md` §1).
* The `activity definition` versus `activity event` distinction (`scorer.md` §3).
* The core entities (`scorer.md` §4).
* Dimensional unit modelling and canonical units (`scorer.md` §5).
* The scoring engine's behaviour: deterministic, explainable, versioned, daily-aggregate, UI-independent (`scorer.md` §6).
* Layered scoring — net points, category totals, balance, momentum (`scorer.md` §7).
* Missing data is not a neutral day (`scorer.md` §8).
* The analysis model (`scorer.md` §11).
* Activity, unit, time, scoring and analysis edge cases (`scorer.md` §16).
* The psychological and product-safety constraints (`scorer.md` §16, final table).

## 0.2 What changes for web

| Area | `scorer.md` (v2, Android) | This document (v1, web) |
| --- | --- | --- |
| Delivery | Play Store APK | URL, installable as a PWA |
| Language | Kotlin | TypeScript |
| UI toolkit | Jetpack Compose | React (or Svelte) with server rendering |
| Source of truth | On-device SQLite/Room | Server Postgres, with an offline capture queue |
| Storage durability | Guaranteed until uninstall | **Evictable by the browser** — the reason the above flips |
| Account | None | Single-user account required |
| Speech capture | `SpeechRecognizer` | Web Speech API where available, server transcription otherwise |
| Layout | Phone-only, one column | Responsive: one column on phone, two on desktop |
| Navigation | Bottom tab bar | Routes + URL state, tab bar on small screens |
| Background work | WorkManager | None in v1 (server-side scheduled jobs if needed) |
| Store policy | Google Play health declaration | Not applicable; privacy policy still required |
| Release cadence | Store review | Deploy at will |

## 0.3 Why web first is the right v1

* **Fastest path to using it yourself daily.** The point of v1 is to find out whether the scoring catalogue is any good (`scorer.md` §19, Phase 0). That question needs weeks of real logging, not a signed build.
* **No store review, no health-apps declaration, no release gate.** You can change a scoring rule and be using the new one a minute later.
* **The desktop keyboard is the best input device you will ever have for this app.** Typed commands — the thing `scorer.md` defers to Phase 4 — are trivially good on web and can ship in v1.
* **It becomes the backend for v2.** Building web first forces you to define the API, the catalogue format, and the scoring conformance vectors up front. The Android app in `scorer.md` §13 already wants a server eventually; this way it arrives to one that already exists and is already proven.

The cost you accept: speech capture is meaningfully worse than Android's, background reminders are weak, and browser storage cannot be trusted. §9 and §13 address each.

---

# 1. What the product actually is

Unchanged. See `scorer.md` §1.

The one thing worth repeating here, because the web makes it easy to violate: **the number is alignment with your own stated priorities, not a measurement of your life.** Web UI conventions push toward dashboards, big scores, and gauge charts. Resist that. The wording rules in `scorer.md` §16 (psychological safety) apply verbatim.

---

# 2. Product structure on the web

Retain **two primary surfaces**, as in `scorer.md` §2 — Log and Progress — but on web they are routes, not tabs, and the layout adapts.

## 2.1 Route map

Making these real URLs is not cosmetic. It gives you back-button semantics, refresh-safety, deep links, and shareable state for free.

```text
/                      → redirect to /log
/log                   → today's capture surface
/log?d=2026-08-14      → capture surface for a past date
/progress              → today
/progress/week         → 7-day
/progress/month        → 30-day
/day/2026-08-14        → a single day in detail
/activities            → activity catalogue and scoring rules
/activities/:id        → one activity, its rule versions and history
/events/:id            → event detail and edit
/checkin               → optional end-of-day outcome check-in
/settings              → preferences
/settings/data         → export, import, deletion
/settings/voice        → speech provider and privacy disclosure
/onboarding            → first-run
```

Every destructive or state-changing action lives behind a form submission or a mutation, never a bare `GET` — a link prefetcher must never be able to delete an event.

## 2.2 Responsive layout

| Breakpoint | Layout |
| --- | --- |
| `< 640px` (phone) | Single column. Bottom tab bar for Log/Progress. Quantity controls sized for thumbs. Capture input pinned above the tab bar. |
| `640–1024px` (tablet) | Single wide column, larger charts, sheet dialogs become centred modals. |
| `> 1024px` (desktop) | Two columns: capture on the left (sticky), today's feed and running totals on the right. Progress becomes a multi-panel view rather than a scroll. |

Design the phone layout first. Realistically most capture happens on a phone; most *review* happens on a laptop. That asymmetry is a gift — it means the Progress view can afford density that would never work on Android.

## 2.3 Log surface

Same functional areas as `scorer.md` §2, with web-specific interaction notes:

| Area | Web implementation note |
| --- | --- |
| Current state | Today's net impact points plus momentum. Server-rendered so it is correct on first paint, not after a hydration flash. |
| Command input | A single always-focused text field is the primary input on desktop. Voice is a button beside it, not a separate mode. |
| Quick activities | Favourites and recents as buttons. On desktop, bind `1`–`9` to the first nine. |
| Activity search | A command palette (`⌘K` / `Ctrl-K`), not a `<select>`. On phone this opens as a full-height sheet. |
| Quantity control | See §2.4 — do not use native mobile pickers, they are inconsistent across browsers. |
| Confirmation card | Shows the interpreted activity, its canonical quantity, and the **marginal** point contribution before saving. |
| Recent activity feed | Today's events with edit, delete and undo. Undo is a toast with a 10-second window plus a permanent undo in the event menu. |
| Date/time override | A date input defaulting to today, and a time input defaulting to now. Always show the resolved absolute date in words, never only "yesterday". |

`scorer.md`'s warning about dropdowns applies with more force on the web: a `<select>` with 30 options is genuinely unusable on a phone browser and renders differently on every platform. Build the palette.

## 2.4 Dynamic quantity controls

The input component still depends on the activity's measurement dimension (`scorer.md` §2), but web input types need care:

| Dimension | Control | Web notes |
| --- | --- | --- |
| Count | Stepper plus numeric field | Use `inputmode="decimal"`, not `type="number"` — `type="number"` has scroll-wheel and locale bugs. Validate yourself. |
| Distance | Number plus unit selector | Unit selector is a segmented control (m / km), not a dropdown. |
| Duration | Number plus unit selector | Offer quick chips (5, 10, 15, 30, 60 min) — they cover most entries with one tap. |
| Occurrence | One tap | Single button, no quantity field at all. |
| Quantity (mass/volume) | Number plus unit selector | Include activity-specific units ("glass") as first-class options; see `scorer.md` §5. |
| Range | Two time inputs | `type="time"` is well supported; compute the duration and display it as you type. |
| Repetition | Count with `+1`/`+5`/`+10` | Steppers must be real buttons for keyboard and screen-reader users. |

Two web-specific rules:

* **Never rely on the mobile keyboard's decimal key existing.** Some locales and keyboards omit it. Always accept both `.` and `,` and normalise.
* **Draft state must survive a refresh.** A half-filled entry lost to an accidental reload is the single most infuriating thing a web app can do. Persist the in-progress entry to `sessionStorage` on every change and restore it on mount.

## 2.5 Progress surface

Content is unchanged from `scorer.md` §2 — Today, 7-day, 30-day, each explaining rather than merely graphing. Web-specific:

* Charts are **inline SVG**, server-rendered where possible. No canvas-only charts: they are invisible to screen readers and blurry on high-DPI displays unless carefully handled.
* Every chart needs a **table equivalent** reachable from the same page (a "view as table" disclosure). This is both the accessibility answer and, in practice, the fastest way for you to debug a scoring rule.
* Provisional data — the current day, or a 7-day window containing incomplete days — must be visually distinct (hatched fill, dashed line) *and* labelled in text. Colour alone is not sufficient (`scorer.md` §16).

## 2.6 Secondary surfaces

As in `scorer.md` §2, these need no primary navigation. On web they are simply routes, which makes them cheaper than on Android — there is no navigation graph to maintain. Ship the activity catalogue view early: being able to read and edit your own scoring rules in a browser tab is most of what Phase 0 needs.

---

# 3. Core data model

Unchanged. See `scorer.md` §3 and §4 for the `activity definition` versus `activity event` distinction and the entity list.

Web/Postgres-specific rules on top of `scorer.md`'s storage rules:

* **UUIDs are generated on the client**, exactly as in `scorer.md`. `crypto.randomUUID()` is available in secure contexts. The client-generated ID is the idempotency key for the write API (§12.3).
* **Store canonical quantities as integers**, in the canonical unit's smallest sensible unit (metres, seconds, items, millilitres, grams, repetitions). JavaScript has no decimal type; every float you introduce is a rounding bug waiting for a diminishing-returns rule. Use `bigint`/`integer` columns in Postgres and `number` in TypeScript with an explicit "these are integers" convention enforced by a branded type.
* **Store points in integer tenths** (`+40` points is stored as `400`). Rounding happens once, at display. This directly implements `scorer.md`'s "convert first, round only at final score stage".
* **Preserve the entered quantity and unit alongside the canonical quantity**, as in `scorer.md`. On web this is doubly important because you will change your unit table while data already exists.
* **Every event carries `client_id` (the client UUID), `created_at`, `updated_at`, `deleted_at`, `revision`, and `source`.** `scorer.md` §13 lists these as sync fields needed "later". On web they are needed on day one, because there is already a client and a server.
* **Soft-delete only.** A `deleted_at` timestamp and a preserved row, never a `DELETE`.

## 3.1 Timezone storage

The web makes this worse than Android does, because the same account is genuinely used from multiple timezones and multiple devices.

Store on every event:

```text
occurred_at        timestamptz   — absolute instant
occurred_tz        text          — IANA zone, e.g. "Asia/Kolkata"
occurred_offset    integer       — minutes, captured at write time
local_date         date          — the date this event belongs to, in occurred_tz
```

`local_date` is denormalised on purpose. Day aggregation is *by local date*, and recomputing local dates from instants at query time across a DST boundary is how you get a day that silently contains 23 or 25 hours of events. Compute it once, on write, and store it.

The client's zone comes from `Intl.DateTimeFormat().resolvedOptions().timeZone`. The user must be able to override it in settings, and the app must tell them which zone a backdated entry is being interpreted in.

---

# 4. Units

Unchanged. See `scorer.md` §5 — dimensions, canonical units, activity-specific conversions such as "one glass".

The only addition: because the scoring engine now runs in two places (§6.2), the unit table is **data, not code**. Ship it as a versioned JSON document that both the server and the client load, and that v2's Kotlin implementation can load unmodified. Do not hard-code conversion factors in a TypeScript constant.

---

# 5. Scoring engine

Behaviourally unchanged. See `scorer.md` §6 — deterministic, explainable, versioned, daily-aggregate, independent of UI and speech. The MVP rule types are the same four: fixed occurrence, linear, capped linear, threshold.

What is new on web is *where it runs* and *how you prove it is right*.

## 5.1 It is a standalone package

```text
packages/scoring/
  src/
    units.ts          — dimension and conversion logic
    rules.ts          — rule type implementations
    aggregate.ts      — daily aggregation
    explain.ts        — human-readable score explanations
    types.ts
  fixtures/
    catalog.json      — the activity catalogue
    units.json        — the unit table
    conformance.json  — golden input/output vectors
  test/
```

No imports from React, from the database, from `fetch`, or from anything web-specific. It takes plain data and returns plain data. This is the same constraint `scorer.md` §12 puts on `ScoreEngine`, `UnitConverter` and `DailyAggregator`, and it exists for the same reason — plus one more: **this package is the specification v2 reimplements.**

## 5.2 Isomorphic execution, server authoritative

Three options existed:

| Option | Verdict |
| --- | --- |
| Client-only scoring | Rejected. The server could not render a correct Progress page, and v2 would have no authority to check against. |
| Server-only scoring | Rejected. Every log becomes a network round-trip; capture stops working offline. |
| Same package, both sides | **Chosen.** |

The rule:

```text
Client computes the marginal contribution optimistically → shows it immediately
Server recomputes the authoritative daily aggregate on write
Client reconciles to the server's number
If they disagree, the server wins and the discrepancy is logged
```

A persistent disagreement means the client and server are running different catalogue versions — which is a real failure mode on the web, where a user can have a tab open for three days. See §13.4.

## 5.3 Conformance vectors

This is the single highest-value artifact this document adds over `scorer.md`, and it is what makes v1 genuinely useful to v2.

`fixtures/conformance.json` is a list of cases, each fully specified:

```json
{
  "id": "capped-linear-split-events",
  "catalog_version": 3,
  "activity": "walking",
  "rule_version": "walking@2",
  "events": [
    { "canonical_quantity": 500, "unit": "metre", "occurred_at": "2026-03-01T09:00:00+05:30" },
    { "canonical_quantity": 500, "unit": "metre", "occurred_at": "2026-03-01T13:00:00+05:30" },
    { "canonical_quantity": 500, "unit": "metre", "occurred_at": "2026-03-01T18:00:00+05:30" },
    { "canonical_quantity": 500, "unit": "metre", "occurred_at": "2026-03-01T21:00:00+05:30" }
  ],
  "expected": {
    "daily_canonical_quantity": 2000,
    "activity_points_tenths": 400,
    "category": "movement",
    "capped": false
  }
}
```

The TypeScript test suite runs every vector. When v2 is built, the Kotlin implementation runs **the same file**. Any divergence between the Android app and the web app becomes a failing test rather than a support mystery.

Seed it with the invariants `scorer.md` §19 Phase 1 already names:

```text
1 km equals two 500 m entries under a linear rule.
Splitting an event does not bypass daily caps.
Deleting an event reverses its contribution.
Editing an event recalculates affected days.
A new scoring rule does not silently rewrite history.
Equivalent units produce equivalent scores.
```

Then add web-specific ones: DST-boundary days, an event edited across a date change, a catalogue version bump mid-day.

## 5.4 Rule versioning

Unchanged from `scorer.md` §6 — future-only by default. Historical events keep the rule version effective at their `occurred_at`.

Web addition: because the catalogue is served to the client, every catalogue payload carries a monotonic `catalog_version`. The client sends the version it scored against; the server rejects writes computed against a version it no longer recognises and asks the client to refresh. This costs one integer and prevents a stale tab from writing scores under a rule you deleted last week.

---

# 6. Layered scoring, and missing data

Both unchanged.

* Layered scoring — net points, category totals, balance indicator, momentum, optional outcomes: `scorer.md` §7.
* Missing data is not a neutral day: `scorer.md` §8.

The web tempts you toward a single hero number more than Android does, because that is what dashboards look like. The MVP display target from `scorer.md` §7 stands:

```text
Today: +35 impact points
Movement: +40
Nutrition: +20
Digital distraction: -25
4 activities logged
```

And "no data" renders as the words *No data*, never as `0`.

---

# 7. Voice and text on the web

This is the largest genuine regression from `scorer.md`, and it needs an honest design rather than an optimistic one.

## 7.1 The pipeline is unchanged

```text
Audio
→ Speech-to-text
→ Command parser
→ Activity resolver
→ Quantity and unit extraction
→ Date/time extraction
→ Validation
→ Confirmation
→ Save event
→ Recalculate day
→ Update visualizer
```

Typed input still enters at the command-parser stage. The parsed-command JSON shape from `scorer.md` §9 is unchanged, as is the confidence policy and the rule that **an LLM may interpret the sentence but never decides the points.**

## 7.2 What the web actually offers

Speech recognition on the web is not one API with uniform support. Plan for a capability ladder, and verify current browser support against MDN and caniuse before building — this area moves.

| Path | Availability | Trade-offs |
| --- | --- | --- |
| **Web Speech API** (`SpeechRecognition` / `webkitSpeechRecognition`) | Chrome and Edge (prefixed, recognition performed server-side by the vendor); Safari 14.1+ (prefixed); **not enabled by default in Firefox** | Free, no audio leaves your infrastructure — but it does leave the *device*, to the browser vendor. Must be disclosed. |
| **`MediaRecorder` → your server → STT** | `MediaRecorder` is broadly supported; codec support differs (Safari historically produces MP4/AAC where Chrome produces WebM/Opus) | Works everywhere, consistent quality, but costs money per utterance and requires network. Negotiate the codec with `MediaRecorder.isTypeSupported()`. |
| **Typed command** | Everywhere | Always available. On desktop it is genuinely faster than speech. |
| **Manual entry** | Everywhere | The floor. Must always work. |

Detect at runtime, in that order, and fall back silently. Never show a microphone button that does nothing.

## 7.3 Hard web constraints

* **Secure context required.** `getUserMedia` and the Web Speech API need HTTPS (or `localhost`). There is no HTTP deployment of this app.
* **A user gesture is required** to start capture. Push-to-talk, exactly as `scorer.md` §9 recommends — which is fortunate, because the web could not support always-listening even if you wanted it.
* **Permission persistence differs.** Desktop browsers remember the microphone grant per origin. iOS Safari has historically re-prompted far more aggressively. Do not build a flow that assumes the grant persists.
* **Recognition ends on its own.** Browser speech recognition stops after a pause and sometimes errors with `no-speech` or `aborted` for no user-visible reason. Treat every session as possibly truncated; show the partial transcript and never auto-save it.
* **Installed PWA behaviour differs from the browser tab**, particularly on iOS. Test microphone capture in the installed app, not only in Safari.
* **A background tab is throttled.** Timers, network, and audio in a hidden tab are unreliable. Anything time-sensitive stops when the tab is not visible; use the Page Visibility API to detect it and pause rather than silently misbehaving.

## 7.4 Privacy consequences

`scorer.md` §9's rule — **do not retain raw audio** — is unchanged and applies to both paths. Store only the transcript, the parsed structure, the confidence, the user's corrections, and which provider was used.

The web adds a disclosure obligation that Android's on-device path could sometimes avoid: **on every path available to you, the audio or the transcript leaves the device.** Chrome's Web Speech API sends audio to Google. Your `MediaRecorder` path sends it to you and then to an STT vendor. `/settings/voice` must say which provider is in use, in plain language, and let the user turn voice off entirely and use text only.

Request microphone permission **only when the user first presses the microphone button** — never on page load, and never during onboarding.

## 7.5 Text commands ship in v1

`scorer.md` defers text and voice together to Phase 4. On web, split them: **typed commands are a v1 feature and voice is a v1 stretch.**

The reason is that the desktop text field is the best input surface this product has. `walked 2km` typed into an always-focused field, parsed, confirmed with `Enter`, is faster than any voice flow and has no permission, network, or vendor-privacy dimension at all. It also exercises the entire parser pipeline, so the voice path — when it lands — is only a transcription adapter in front of code that already works.

Support the same command shapes from `scorer.md` §9: simple entry, backdated entry, multiple activities in one sentence, correction, undo, and the ambiguous case that must ask for clarification.

---

# 8. Visualizer

Conceptually unchanged. See `scorer.md` §10 — three horizons (today's state, recent momentum from a rolling average, long-term consistency), and specifically **do not** drive the main visual from a lifetime cumulative score.

The MVP target from `scorer.md` §10 is the right one for web too:

```text
Today's points → central energy indicator
Seven-day average → direction and intensity
Category balance → segments surrounding the indicator
```

Web implementation notes:

* **Inline SVG**, animated with CSS transforms and opacity. Avoid animating layout properties; they cause reflow on every frame on low-end phones.
* **Respect `prefers-reduced-motion`.** When set, transition instantly to the new state rather than animating. This is an accessibility requirement, and it also directly serves `scorer.md`'s "score animation becomes manipulative" mitigation — a version of the app with no animation at all must still be fully informative.
* **Server-render the resting state.** The indicator should be correct in the initial HTML, then hydrate into its animated form. A visualizer that pops in after 800ms of blank space undermines the whole feeling.
* **Never encode meaning in colour alone.** Every state needs a shape, an icon, or a label. Both an accessibility requirement and `scorer.md` §16's explicit mitigation.

---

# 9. Analysis model

Unchanged. See `scorer.md` §11 — daily calculations, trend metrics, and the later outcome-association analysis with its minimum-sample thresholds and its careful "association, not causation" labelling.

One web affordance worth using: because Progress is a URL, every insight can be **linked to its underlying data**. "Your 7-day average is +22" should link to `/progress/week`, and each contributing day should link to `/day/2026-08-14`. On Android that is a navigation graph; here it is an `<a href>`. Use it — being able to click from a summary straight to the events that produced it is how you will catch scoring bugs.

---

# 10. Recommended web architecture

## 10.1 Stack

| Concern | Recommendation | Why |
| --- | --- | --- |
| Language | **TypeScript**, strict mode | The scoring engine's correctness depends on the type system carrying units and dimensions. Use branded types for canonical quantities. |
| Framework | **Next.js (App Router)** or SvelteKit | Server rendering matters here: today's score must be correct in the first paint. Either gives you routes, server actions, and a deployment story. |
| Database | **Postgres** | `numeric`/`bigint` for quantities, `timestamptz` for instants, real constraints. Supabase is a reasonable host and you already know it (`scorer.md` §13). |
| Data access | A thin repository layer, or Drizzle/Prisma | Keep raw SQL out of components. The repository interfaces mirror `scorer.md` §12's list. |
| Auth | Supabase Auth, magic link | See §11. |
| Styling | Tailwind or CSS modules | No opinion; ship whichever you write faster. |
| Charts | Hand-written SVG, or a headless chart library | Avoid heavy charting bundles. These charts are simple and the bundle cost is real on a phone. |
| State | Server state via the framework's data layer; local UI state only in components | Do not introduce a global client store for data the server owns. |
| Tests | Vitest for the scoring package, Playwright for capture flows | The scoring package needs exhaustive unit tests; the UI needs three or four end-to-end paths. |

If you would rather keep the backend in **FastAPI** (as `scorer.md` §13 notes you already do), that works — but then the scoring engine must be reimplemented in Python and validated against `conformance.json`, which means maintaining three implementations by the time v2 ships instead of two. Recommendation: keep v1 in one language end to end.

## 10.2 Module layout

Mirrors `scorer.md` §12's module boundaries, in web idiom:

```text
apps/
  web/
    app/
      log/
      progress/
      activities/
      day/
      settings/
      api/
    components/
    lib/

packages/
  scoring/          — pure; the v2 specification (§5.1)
  parsing/          — command parser; pure
  domain/           — entity types, validation, shared contracts
  db/               — schema, migrations, repositories
  ui/               — presentational components
```

The interfaces from `scorer.md` §12 survive by name — `ActivityRepository`, `ScoringRuleRepository`, `ActivityEventRepository`, `ScoreEngine`, `UnitConverter`, `DailyAggregator`, `InsightsEngine`, `CommandParser`, `SpeechTranscriber`, `TimeZoneProvider`. Keeping the names identical across v1 and v2 is worth more than it sounds; it makes the two codebases mutually readable.

`packages/scoring` and `packages/parsing` must not import from `packages/db` or from anything in `apps/web`. Enforce it with a lint rule, not with discipline.

## 10.3 API surface

| Endpoint | Behaviour |
| --- | --- |
| `GET /api/catalog` | Activities, units, and active rule versions. Returns `catalog_version` and an `ETag`. Cacheable. |
| `POST /api/events` | Create. **Idempotent on the client-generated UUID** — a retry returns the existing event rather than a duplicate. |
| `PATCH /api/events/:id` | Edit. Writes an `event_revision` row; recalculates every affected day. |
| `DELETE /api/events/:id` | Soft delete. Recalculates. |
| `GET /api/days/:date` | The day's events, totals, category breakdown, and completeness state. |
| `GET /api/trends?from=&to=` | Trend metrics per `scorer.md` §11. |
| `POST /api/parse` | Text command in, parsed-command JSON out. Never writes. |
| `POST /api/transcribe` | Audio in, transcript out. Rate-limited. Never persists audio. |
| `GET /api/export` | Full JSON or CSV export of everything. |
| `POST /api/checkin` | Optional daily outcome ratings. |

Two properties that are not negotiable:

* **Idempotency.** `POST /api/events` keyed on the client UUID. This is what makes the offline queue safe to retry, and it directly answers `scorer.md`'s "same voice command submitted twice" and "event upload retried" edge cases.
* **Parsing never writes.** `/api/parse` and `/api/transcribe` are pure transformations. Only a confirmed user action calls `/api/events`. This preserves `scorer.md` §9's "confirmation before committing" default.

---

# 11. Persistence, offline, and the storage decision

This is the decision that most distinguishes v1 from v2, so it gets its own section.

## 11.1 Why local-first flips on the web

`scorer.md` §13 recommends local-first with the on-device database as the source of truth, and for Android that is clearly right: app-private storage survives until the user uninstalls.

The browser gives no such guarantee.

* **Safari's Intelligent Tracking Prevention deletes script-writable storage** — IndexedDB, localStorage, service worker registrations — after roughly seven days without user interaction with the site, unless the site has been added to the Home Screen. A tracker built for personal use is exactly the app you might not open for a week.
* **Chrome's storage is best-effort by default** and evictable under pressure. `navigator.storage.persist()` can request durability, but the grant is heuristic and can be refused.
* **Private browsing windows** may provide IndexedDB that vanishes with the session, or a much smaller quota.
* **Clearing site data is one menu item away**, and users do it routinely for reasons unrelated to your app.

Losing six weeks of logs to a browser housekeeping heuristic would end the experiment. So:

> **For web v1, the server is the source of truth.** The browser holds a cache and an outbound queue, never the only copy.

This is the inverse of `scorer.md` §13, and it is deliberate. It is also, conveniently, the thing `scorer.md` §13 says you will eventually need anyway ("cloud becomes useful for: multiple devices, backup and restoration, web dashboard, cross-device analytics"). v1 just gets there first.

## 11.2 What "offline-tolerant" means here

Capture must never fail because the network is down. It does not have to mean the whole app works offline.

```text
User logs an activity
→ Write to the local outbox (IndexedDB) with a client UUID
→ Optimistically update the UI using the local scoring engine
→ Attempt POST /api/events
   → success: mark synced, reconcile to the server's authoritative totals
   → failure: leave in outbox, retry with backoff, show a "pending" badge
```

Rules:

* The outbox is a **queue of intents**, not a mirror of the database. It holds unsent writes only, and drains.
* Every queued write carries its client UUID, so retries are idempotent (§10.3).
* Show pending state honestly — a small "not yet saved" marker on the event row. Never claim an event is saved when it is sitting in a queue.
* On reconnect, drain the queue oldest-first, then refetch the affected days rather than trusting local arithmetic.
* If a queued write is rejected (stale catalogue version, validation failure), surface it to the user with the original entry intact for correction. Never drop it silently.

Reading offline is a bonus: cache the catalogue and the last few days via the service worker so the app opens and shows something. If it is not cached, show an honest offline state.

## 11.3 PWA

Ship a web app manifest and a service worker in v1. Installability is what makes this feel like an app on a phone, and — per §11.1 — being added to the Home Screen is also what protects storage from Safari's eviction heuristics.

* **Manifest**: name, icons (including maskable), `display: standalone`, theme colour, `start_url: /log`.
* **Service worker**: cache the app shell and the catalogue. Use a network-first strategy for data and cache-first only for static assets. A stale-cached score is worse than a spinner.
* **Update handling**: when a new service worker is waiting, tell the user and offer to reload. Do not silently activate mid-entry.
* **iOS notes**: web push requires the PWA to be installed to the Home Screen (iOS 16.4+). Do not plan v1 around push reminders.

## 11.4 Multi-tab and stale-tab handling

A web-only class of problem, absent from `scorer.md` entirely:

* Two tabs open, both logging → both writes are idempotent and both land, but each tab's local totals drift. Use `BroadcastChannel` to notify sibling tabs of a write, and have them refetch.
* A tab left open for days holds a stale catalogue → the `catalog_version` check (§5.4) rejects its writes and prompts a refresh.
* A tab left open across midnight still thinks it is yesterday → recompute "today" on visibility change, not only on mount.
* The session expires while a tab is idle → a queued write returns 401. Re-authenticate and drain the queue; do not discard it.

---

# 12. Auth and privacy

## 12.1 Auth

`scorer.md` §18 recommends no account for the personal MVP. On web that is not available — a server-authoritative store needs to know whose data it is.

Recommendation: **single-user account, magic-link email sign-in, long-lived session.** No password, no social login, no profile. The sign-in flow should be something you touch about twice a year.

* Row-level security on every table keyed by user ID. If you use Supabase, use its RLS rather than trusting application code alone.
* Sessions in `HttpOnly`, `Secure`, `SameSite=Lax` cookies. No tokens in `localStorage`.
* CSRF protection on every mutating route.
* Session expiry must never destroy an in-progress entry (§11.4).

## 12.2 Privacy

The default posture from `scorer.md` §17 carries over, adjusted for the fact that data is now server-side by design:

* **No raw audio retention**, on any path.
* **HTTPS everywhere**; the app cannot run without it anyway (§7.3).
* **Encryption at rest** for the database; whatever your host provides.
* **Minimal third-party JavaScript.** Every analytics SDK, font CDN, and error reporter is a third party receiving request metadata about a health-adjacent app. Self-host fonts. If you want error reporting, scrub the payloads.
* **A strict Content-Security-Policy.** No inline scripts, no wildcard sources. This is the web's version of `scorer.md`'s permission-minimisation posture.
* **User-accessible export** (`GET /api/export`) and **user-accessible deletion**, both reachable from `/settings/data`.
* **Clear disclosure of transcription providers** (§7.4).
* A privacy policy page. There is no Play Store health declaration to file, but the sensitivity of the data is identical and a public URL needs a policy.

The `scorer.md` §17 observation stands: activity logs covering food, sleep, mental wellbeing, substances, relationships or productivity are highly sensitive. Nothing about being a web app makes that less true; it makes it more true, because the data is now sitting in a database with an internet-facing API.

---

# 13. Recommended v1 boundary

## 13.1 Include in v1

| Feature | v1 behaviour |
| --- | --- |
| Platform | Responsive web, installable as a PWA |
| Users | One account, single user |
| Activity catalogue | Seeded catalogue, editable through `/activities` |
| Categories | Approximately 4–7 |
| Measurement types | Count, duration, distance, occurrence |
| Rule types | Fixed, linear, capped linear, threshold |
| Manual entry | Command palette search, favourites, quantity, unit, date/time |
| Text commands | **Yes — in v1** (see §7.5) |
| Voice | Stretch goal: Web Speech API where available, with disclosure |
| Event management | Edit, delete, undo |
| Analysis | Today plus 7-day trend |
| Visualizer | Simple momentum/energy indicator in SVG |
| Storage | Server Postgres, offline capture queue |
| Auth | Magic link |
| Export | JSON and CSV |
| Privacy | No raw audio, strict CSP, minimal third parties |
| Rule history | Versioned, future-only |
| Conformance vectors | **Yes — this is what v2 consumes** |

## 13.2 Exclude from v1

Everything in `scorer.md` §15's exclusion list, plus these web-specific ones:

* Full offline operation (only capture is offline-tolerant).
* Push notifications and reminders.
* Multi-user, sharing, or any collaborative feature.
* Real-time sync between devices (refetch on focus is sufficient).
* Native app wrappers (Capacitor, Tauri, TWA) — that is what v2 is for.
* Health Connect, HealthKit, wearables.
* Server-side LLM parsing, if a deterministic parser handles your actual command vocabulary. Start with rules and regexes; reach for a model only when you have collected real failures.
* 30-day analysis (7-day first; 30-day needs 30 days of data before it means anything).

---

# 14. Web-specific edge cases

`scorer.md` §16's tables all still apply — activity and unit, voice and text, time, scoring, data and synchronisation, analysis, psychological safety. Read them as part of this document.

These are the additional ones the web introduces.

## 14.1 Browser environment

| Edge case | Required policy |
| --- | --- |
| User refreshes mid-entry | Restore the draft from `sessionStorage` |
| User presses browser Back from a modal | Close the modal, do not navigate away and lose the entry |
| Two tabs open, both logging | Idempotent writes; `BroadcastChannel` notify; refetch on focus |
| Tab open across midnight | Recompute "today" on visibility change |
| Tab open across a catalogue change | `catalog_version` mismatch → prompt refresh, reject the write |
| Tab throttled in background | Pause timers; do not attempt capture in a hidden tab |
| Private browsing window | Detect restricted storage; warn that offline queueing is unavailable |
| Browser storage evicted | Server is the source of truth; cache rebuild is transparent |
| Service worker serves a stale build | Version the shell; prompt to reload when an update is waiting |
| Slow 3G first load | Server-render today's score; budget the initial bundle (§15) |
| JavaScript fails to load or is blocked | Core Log and Progress views must render server-side and be readable |
| User zooms to 200% | Layout must not break; no fixed pixel heights on content containers |
| Very long activity name | Truncate with a tooltip and a full accessible name |
| Clock skew on the client | Server stamps `created_at`; client supplies `occurred_at`, validated against a sane range |

## 14.2 Network and API

| Edge case | Required policy |
| --- | --- |
| Request times out after the server committed | Idempotent retry returns the existing event |
| Session expires mid-entry | Re-authenticate, then drain the queue; never discard the entry |
| Server returns 500 on write | Keep in outbox, retry with backoff, show pending state |
| Server rejects a write as invalid | Surface the error with the original input intact for correction |
| Client and server totals disagree | Server wins; log the discrepancy with both catalogue versions |
| Export requested for a large range | Stream the response; do not build it in memory |
| Transcription endpoint rate-limited | Fall back to text entry with a clear message |
| Transcription vendor is down | Fall back; never block logging |
| User double-submits the confirmation | Disable on submit; idempotency key makes the second write a no-op |

## 14.3 Web speech

Extends `scorer.md` §16's voice table:

| Edge case | Required behaviour |
| --- | --- |
| Browser has no speech API | Hide the microphone; show the text field. Do not show a dead button |
| Page served over HTTP | Speech and microphone are unavailable by definition; deployment must be HTTPS |
| Permission denied | Fall back to text permanently for this origin; explain how to re-enable |
| Permission prompt dismissed without choosing | Treat as not-yet-granted, not as denied; allow retry |
| Recognition ends with `no-speech` | Show "didn't catch that", keep the input open |
| Recognition truncates mid-sentence | Show the partial transcript; never auto-save |
| Microphone in use by another tab or app | Report the conflict; fall back to text |
| Recording in an installed PWA behaves differently | Test the installed context separately from the browser tab |
| Codec unsupported by the STT vendor | Negotiate via `MediaRecorder.isTypeSupported()`; transcode server-side if needed |
| User speaks while offline | Queue is not viable for audio; state plainly that voice needs a connection |

---

# 15. Accessibility and performance

Neither is optional, and on the web both are cheap if handled from the start and expensive to retrofit.

## 15.1 Accessibility

* Every interactive element is a real `<button>` or `<a>`. Steppers, chips, and palette entries included.
* Full keyboard operation: `⌘K` opens the palette, arrows navigate, `Enter` confirms, `Escape` closes.
* Focus is trapped inside modals and sheets, and returns to the trigger on close.
* Score changes are announced via a polite live region — the visualizer's movement alone is not perceivable to everyone.
* Colour is never the only signal for positive, negative, provisional, or pending (`scorer.md` §16).
* `prefers-reduced-motion` is respected everywhere.
* Charts have table equivalents (§2.5).
* Contrast meets WCAG AA at minimum.

## 15.2 Performance budgets

Set these as numbers you actually measure, on a mid-range phone over a throttled connection:

| Metric | Budget |
| --- | --- |
| Initial JS (compressed) | < 150 KB |
| Time to interactive on the Log view, 4G | < 2.5 s |
| Time from confirm to visible score update | < 100 ms (optimistic, local scoring) |
| Time from confirm to server-confirmed | < 800 ms typical |
| Progress view with 90 days of data | < 1 s |

The 100ms optimistic-update budget is the one that determines whether the app feels good. It is also the entire justification for running the scoring engine client-side (§5.2).

---

# 16. Decisions

`scorer.md` §18 lists the product decisions and their recommended defaults. Those defaults stand for v1 except where the web forces a different answer:

| Decision | `scorer.md` default (v2) | **v1 web default** | Why it changed |
| --- | --- | --- | --- |
| Storage | Local-first | **Server-authoritative** | Browser storage is evictable (§11.1) |
| Account | None | **Magic-link, single user** | A server store needs an owner |
| Synchronisation | Not needed | **Implicit — the server is the store** | Falls out of the above |
| Offline | Fully offline | **Capture offline-tolerant, reads best-effort** | Outbox queue, not a local database |
| Voice provider | Platform recogniser | **Web Speech API where available, server STT otherwise, text always** | No uniform browser speech API |
| Voice in MVP | Yes | **Stretch; text commands ship instead** | Typed commands are better on desktop and cheaper to build |
| Text commands | Phase 4 | **v1** | The keyboard is the web's advantage |
| Reminders | End-of-day, later | **None in v1** | Web push is unreliable, especially on iOS |
| Scoring location | On-device | **Both, server authoritative** | Optimistic UI plus a single source of truth |
| Deployment | Play Store | **Continuous deploy** | No review gate |

Everything else — the alignment framing, the fixed seed catalogue, user-owned (never AI-generated) scoring, one primary dimension per activity, daily-aggregate scoring, activity and category caps, future-only rule updates, net points plus categories, explicit no-data state, confirm before saving, no raw audio, optional outcomes later, abstract momentum indicator first, editable history with recalculation, JSON/CSV export — is unchanged from `scorer.md` §18.

---

# 17. Implementation phases

## Phase 0 — Validate the scoring model

Identical to `scorer.md` §19 Phase 0, and still the most important phase. Define ~20 activities, categories, dimensions and rule types; simulate 30+ representative days; check that one easy activity cannot game the total; check that bad days are not excessively punitive.

On web this phase produces two files rather than a throwaway spreadsheet:

* `packages/scoring/fixtures/catalog.json`
* `packages/scoring/fixtures/conformance.json`

Both survive into production, and both are what v2 inherits.

## Phase 1 — Scoring package

`packages/scoring` and `packages/domain`, pure TypeScript, no framework. Units, conversions, rule types, daily aggregation, explanations. Every invariant from `scorer.md` §19 Phase 1 as a passing conformance vector.

Deliverable: a package with no dependencies and a green test suite. Runnable from a Node script against fake data before any UI exists.

## Phase 2 — Persistence and API

Postgres schema, migrations, repositories, and the API surface from §10.3. Idempotent writes. Soft deletes with revisions. Day recalculation on write, edit and delete. Auth and RLS.

Deliverable: you can log a week of events with `curl` and read back correct daily totals.

## Phase 3 — Log surface

The capture UI: server-rendered today state, command palette, dynamic quantity controls, favourites and recents, confirmation card, event feed, edit/delete/undo, backdated entry, draft persistence.

Deliverable: you start logging your real days. Everything after this point is improvement, not blocking.

## Phase 4 — Progress surface

Daily totals, category breakdown, activity timeline, 7-day trend, top contributors and reducers, explicit missing-data state, the SVG momentum indicator, and table equivalents for every chart.

## Phase 5 — Text commands

`packages/parsing`: activity resolution with aliases, quantity and unit extraction, date/time extraction, multi-activity commands, corrections, undo, and the confidence policy from `scorer.md` §9. Wired to `POST /api/parse` and to the always-focused desktop input.

## Phase 6 — Offline queue and PWA

IndexedDB outbox, retry with backoff, pending states, `BroadcastChannel` multi-tab handling, manifest, service worker, install prompt, update flow.

## Phase 7 — Voice

`SpeechTranscriber` with two implementations behind one interface: Web Speech API and `MediaRecorder` → `POST /api/transcribe`. Capability detection, permission flow, partial transcripts, provider disclosure in `/settings/voice`.

Because Phase 5 already built the parser, this phase is only an adapter.

## Phase 8 — Hardening

Export and import, accessibility audit, CSP, performance budgets enforced in CI, database backups, migration safety, and the 30-day analysis view once 30 days of data exist.

## Phase 9 — Outcomes

The optional daily check-in (mood, energy, focus, stress, satisfaction), minimum-sample insight rules, and association analysis, exactly as `scorer.md` §19 Phase 6 describes — including the discipline of labelling associations as associations.

---

# 18. What v1 hands to v2

The purpose of keeping `scorer.md` intact is that v2 is a real plan, not a hypothetical. When the Android app in `scorer.md` gets built, v1 should have already answered the hard questions and produced reusable assets:

| Artifact from v1 | How v2 uses it |
| --- | --- |
| `catalog.json` | Loaded verbatim by the Kotlin app. The catalogue format is platform-neutral by design. |
| `units.json` | Same. |
| `conformance.json` | The Kotlin `ScoreEngine` runs the identical vectors. Divergence is a test failure, not a mystery. |
| The API in §10.3 | Already exists and is already exercised. `scorer.md` §13's "add cloud synchronisation when needed" is already done. |
| The interface names in §10.2 | Identical names in Kotlin — the two codebases stay mutually readable. |
| A validated scoring model | Weeks of real personal data proving which rules feel right. This is the thing that cannot be shortcut. |
| Real command-parsing failures | The alias table and parser edge cases, discovered by use rather than guessed. |

And v2 keeps what only native can give: reliable local storage, real background work, proper reminders, better on-device speech, and Health Connect if it ever earns its place.

The one thing to hold to across both: **v2 inherits v1's scoring behaviour, not the other way round.** If the Kotlin implementation disagrees with a conformance vector, the Kotlin implementation is wrong until you deliberately change the vector and version the rule.

---

# 19. Default v1 specification

The strongest first version:

> A responsive, installable web app at a single URL, behind a magic-link sign-in for one user. Two primary surfaces: Log and Progress. Capture is by searchable command palette, quick-add buttons, and typed natural-language commands; voice is added once the parser is proven. Every activity has one canonical measurement dimension and a versioned deterministic scoring rule, evaluated by a pure TypeScript package that runs on both the client (optimistically, for a sub-100ms response) and the server (authoritatively). Postgres is the source of truth; the browser holds a cache and an outbound queue so that capture never fails offline. Events are aggregated by local date and shown as net impact points, category contributions and 7-day momentum, with missing data shown as missing rather than as zero. The product describes alignment with personal priorities, never objective life quality.

The most important artifact remains the one `scorer.md` §20 names: **the scoring catalogue**, containing every initial activity with its units, aliases, category, rule type, rule parameters, daily cap and worked examples. On web it gains a companion of equal importance — **the conformance vector file** that proves the catalogue scores identically everywhere it runs, today in TypeScript and tomorrow in Kotlin.

Build those two files before you build a single screen.
