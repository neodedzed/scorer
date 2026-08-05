# 1. What the product actually is

You are building a **personal decision-impact tracker**:

> **Activity capture → quantity normalization → deterministic scoring → daily aggregation → progress visualization**

The voice interface is only one way to capture information. The real product is the combination of:

1. **An activity ledger** — what happened, when, and in what quantity.
2. **A scoring engine** — how each activity affects the day.
3. **An interpretation layer** — what today, this week, and the broader trend look like.

One important distinction:

* If you assign points to walking, eating apples, scrolling reels, studying, and so on, the app measures **alignment with your predefined model of a good day**.
* It does not yet prove that the user’s life actually improved.
* To measure perceived improvement, you would eventually add a small daily outcome check-in such as mood, energy, focus, stress, or satisfaction. You could then analyze associations between activities and outcomes without claiming causation.

A safer product description would therefore be:

> “A visual activity and decision tracker that shows how closely your daily actions align with your personal priorities.”

That is more defensible than calling the number a literal “life score.”

---

# 2. Recommended product structure

You can retain **two primary screens**, but you will still need several secondary sheets or settings screens.

## Primary screen 1: Log

This is the operational home screen.

It should contain:

| Area                 | Function                                                     |
| -------------------- | ------------------------------------------------------------ |
| Current state        | Today’s net impact points and a small momentum visualization |
| Voice/text switch    | Switches between push-to-talk and typed command input        |
| Quick activities     | Frequently used and recently used activities                 |
| Activity search      | Searchable selector rather than a traditional long dropdown  |
| Quantity control     | Changes based on the activity’s measurement type             |
| Confirmation card    | Shows the interpreted activity before saving                 |
| Recent activity feed | Shows today’s logs with edit, delete, and undo               |
| Date/time override   | Allows backdated entries such as “yesterday evening”         |

A conventional dropdown will become cumbersome once you have more than approximately 15–20 activities. A better mobile interaction is:

* Searchable bottom sheet.
* Recent activities at the top.
* Favourite activities below.
* Categories below that.
* Full search as fallback.

### Dynamic quantity controls

The input component should depend on the selected activity:

| Measurement type | Example                      | Appropriate input                  |
| ---------------- | ---------------------------- | ---------------------------------- |
| Count            | Apples, glasses of water     | Stepper and numeric keypad         |
| Distance         | Walking, running             | Number plus metre/kilometre picker |
| Duration         | Meditation, reels, reading   | Number plus minute/hour picker     |
| Occurrence       | Made the bed, called family  | One-tap completion                 |
| Quantity         | Water, food, caffeine        | Number plus volume/weight unit     |
| Range            | Sleep                        | Start and end time                 |
| Repetition       | Push-ups, practice questions | Count with quick increments        |

For the MVP, restrict each activity to **one primary measurement dimension**. For example:

* Walking → distance.
* Meditation → duration.
* Apple → count.
* Workout → session.
* Reels → duration.

Do not infer walking distance from walking duration unless you explicitly create a conversion policy. They are different measurements.

---

## Primary screen 2: Progress

This screen explains the data rather than merely graphing it.

Recommended structure:

### Today

* Net impact points.
* Number of activities logged.
* Category breakdown.
* Timeline showing when activities occurred.
* Activities that contributed the most.
* Activities that reduced the score the most.
* Comparison with the user’s recent typical day.

### Seven-day view

* Daily net-impact trend.
* Rolling momentum.
* Positive versus negative contribution.
* Category consistency.
* Most frequent activities.
* Days with incomplete or sparse logging.

### Thirty-day view

* Weekly averages.
* Distribution of good, neutral, and poor-alignment days.
* Category trends.
* Activities becoming more or less frequent.
* Optional comparison with outcome ratings.

### Necessary secondary surfaces

These do not need primary navigation tabs:

* Activity catalogue and scoring rules.
* Event edit screen.
* Settings.
* Data export and deletion.
* Voice/privacy settings.
* Onboarding.
* Optional end-of-day check-in.
* Activity rule history.

---

# 3. The core data-model distinction

The system must distinguish between an **activity definition** and an **activity event**.

## Activity definition

This describes what an activity means.

Example:

```text
Activity: Walking
Category: Movement
Measurement dimension: Distance
Canonical unit: Metres
Default input unit: Kilometres
Rule: +10 points per 500 metres
Maximum daily contribution: +60 points
```

## Activity event

This records something that actually happened.

Example:

```text
Activity: Walking
Quantity entered: 2
Unit entered: Kilometres
Canonical quantity: 2,000 metres
Occurred at: 6:20 PM
Source: Voice
Raw input: "I walked two kilometres"
```

The activity definition can change over time. The historical event should not.

---

# 4. Recommended core entities

| Entity                  | Important fields                                                                   |
| ----------------------- | ---------------------------------------------------------------------------------- |
| `activity_category`     | ID, name, sort order, category weight, active status                               |
| `activity_definition`   | ID, name, aliases, category, measurement dimension, default unit, active status    |
| `unit_definition`       | ID, name, symbol, measurement dimension, conversion factor                         |
| `activity_allowed_unit` | Activity ID, unit ID, whether it is the default                                    |
| `scoring_rule_version`  | Activity ID, version, rule type, parameters, effective date                        |
| `activity_event`        | ID, activity ID, quantity, unit, canonical quantity, occurrence time, source, note |
| `event_revision`        | Event ID, prior values, edit reason, revision timestamp                            |
| `daily_outcome`         | Date, mood, energy, focus, stress, satisfaction, note                              |
| `daily_summary_cache`   | Date, calculated totals, rule-set version, calculation timestamp                   |
| `voice_parse_record`    | Transcript, interpreted fields, confidence, accepted/corrected status              |

You do not necessarily need all of these as separate database tables in the first version. A pragmatic MVP can use:

* `activities`
* `scoring_rule_versions`
* `activity_events`
* `daily_outcomes`
* `daily_summary_cache`

Aliases and allowed units can initially be stored as structured JSON on the activity definition.

## Important storage rules

* Use UUIDs generated on the device.
* Preserve the original entered quantity and unit.
* Also store the normalized canonical quantity.
* Use integers or database decimal values for quantities, not imprecise floating-point calculations.
* Treat summary rows as disposable caches.
* Treat activity events as the source of truth.
* Use soft deletion or event revisions rather than silently removing historical data.

---

# 5. Unit modelling

Do not store a unit as an arbitrary string such as `"km"` or `"apple"`.

Each unit should belong to a dimension:

| Dimension  | Canonical unit |
| ---------- | -------------- |
| Distance   | Metre          |
| Duration   | Second         |
| Count      | Item           |
| Mass       | Gram           |
| Volume     | Millilitre     |
| Occurrence | Session        |
| Repetition | Repetition     |

Examples:

```text
2 kilometres → 2,000 metres
30 minutes → 1,800 seconds
2 apples → 2 items
750 millilitres → 750 millilitres
```

Some units are activity-specific:

* A “glass” might mean 250 ml for water.
* A “serving” may have a different meaning for different foods.
* A “session” cannot be globally converted into a duration.

Store these conversions on the activity or activity-unit relationship rather than treating them as universal.

---

# 6. Scoring-engine design

The scoring engine should be:

* Deterministic.
* Explainable.
* Versioned.
* Independent of the UI.
* Independent of voice or AI.
* Recalculable from activity events.
* Tested separately from the rest of the application.

An LLM may interpret “I walked for two kilometres,” but it should never independently decide how many points that deserves.

## Basic scoring flow

```text
Entered quantity
→ Validate unit
→ Convert to canonical quantity
→ Aggregate relevant activity quantity
→ Apply scoring rule
→ Apply cap or diminishing-return policy
→ Calculate contribution to the day
→ Return score plus explanation
```

A simple linear rule might be:

```text
normalized_units = canonical_quantity / base_quantity
score = normalized_units × points_per_base_quantity
```

Illustrative example:

```text
Base quantity: 500 metres
Points per base quantity: +10
Walking quantity: 2,000 metres

2,000 / 500 = 4 units
4 × 10 = +40 points
```

## Score the daily aggregate, not each event independently

Suppose an activity has diminishing returns or a daily cap.

The following should normally produce the same daily result:

```text
One walking event of 2 km
```

and:

```text
Four walking events of 500 m
```

Therefore:

```text
daily_activity_score = rule(sum of the day's canonical quantities)
```

When a new event is added, the immediate contribution shown to the user can be:

```text
marginal_contribution =
    rule(previous_daily_quantity + new_quantity)
    - rule(previous_daily_quantity)
```

This prevents users from bypassing caps or diminishing returns by splitting one activity into many smaller events.

---

## Scoring-rule types

You will eventually need several rule forms.

| Rule type               | Example                                                      |
| ----------------------- | ------------------------------------------------------------ |
| Fixed occurrence        | +10 whenever the activity is completed                       |
| Linear                  | +10 per 500 metres                                           |
| Capped linear           | +10 per 500 metres, maximum +60 per day                      |
| Threshold               | +20 after reaching at least 15 minutes                       |
| Tiered                  | First 30 minutes worth one rate, later minutes another       |
| Diminishing return      | First unit gives full points, later units progressively less |
| Target range            | Highest score within a desired range                         |
| Penalty after allowance | First 15 minutes neutral, negative points afterward          |
| Binary daily            | Either the daily condition was met or it was not             |
| Composite               | Depends on quantity, timing, category, or related events     |

For the MVP, support only:

1. Fixed occurrence.
2. Linear.
3. Capped linear.
4. Threshold.

Tiered and range-based scoring can follow later.

---

## Scoring-rule versioning

Changing the walking score from `+10 per 500 m` to `+8 per 500 m` creates a difficult historical question.

You need one of three policies:

1. **Future-only:** Existing history keeps the old rule.
2. **Full recalculation:** All history changes.
3. **Selectable:** User chooses whether to recalculate.

Recommended default:

> Rule changes apply prospectively. Historical entries retain the rule version that was effective when the activity occurred.

Store:

```text
rule_version_id
effective_from
effective_until
rule_type
rule_parameters
```

A deliberate “recalculate history” operation can be added later.

---

# 7. Avoid relying on one undifferentiated score

A single total creates undesirable compensation:

```text
Large amount of one positive activity
→ completely offsets several unrelated negative activities
```

For example, users may discover that repeating one easy positive action allows them to mathematically cancel something they actually want to reduce.

Use several layers:

1. **Net impact points** — the signed total the user initially described.
2. **Category totals** — movement, nutrition, focus, recovery, relationships, and so on.
3. **Balance indicator** — whether progress is distributed across selected priorities.
4. **Momentum** — recent trajectory over seven or fourteen days.
5. **Optional outcome ratings** — how the user actually felt or performed.

A category can have its own cap so that one category cannot dominate the entire day.

For the MVP, show:

```text
Today: +35 impact points
Movement: +40
Nutrition: +20
Digital distraction: -25
4 activities logged
```

Do not immediately force this into an arbitrary `73/100 life score`.

---

# 8. Missing data is not a neutral day

This distinction must exist throughout the product:

* No activity logged.
* Activity explicitly did not happen.
* The day is partially logged.
* The day is complete.
* The user forgot to log.

A day with no records cannot automatically be interpreted as a zero-quality day.

Possible approaches:

* Show “No data” instead of zero.
* Let the user mark a day complete.
* Display “5 activities logged” beside the score.
* Use reminders to complete the day.
* Exclude incomplete days from some averages.
* Show a logging-completeness indicator.

Without this distinction, the analytics will mostly measure how consistently the user remembered to use the app.

---

# 9. Voice and text architecture

Text and voice should enter the same pipeline after transcription.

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

Typed input begins at the command-parser stage.

A parsed command should resemble:

```json
{
  "action": "log_activity",
  "items": [
    {
      "activity_id": "walking",
      "quantity": 2,
      "unit": "kilometre",
      "occurred_at": "today",
      "confidence": 0.97
    }
  ],
  "unresolved_fields": []
}
```

## Do not build an always-listening voice agent for the MVP

Use push-to-talk:

1. User taps or holds the microphone.
2. The app records one utterance.
3. Transcript appears.
4. Parsed event appears.
5. User confirms or corrects it.

Android’s built-in `SpeechRecognizer` requires microphone permission, may use a remote recognition service depending on the device implementation, offers an on-device variant only where supported, and is explicitly not designed for continuous recognition. ([Android Developers][1])

## Voice commands to support

### Simple entry

> “I walked two kilometres.”

### Backdated entry

> “I ate two apples this morning.”

### Multiple activities

> “I walked one kilometre and meditated for ten minutes.”

### Correction

> “Actually, make that three apples.”

### Undo

> “Remove the last activity.”

### Ambiguous entry

> “I exercised.”

The final example requires clarification because the quantity and possibly the exact activity are missing.

## Confidence policy

| Confidence | Behaviour                          |
| ---------- | ---------------------------------- |
| High       | Show ordinary confirmation card    |
| Medium     | Highlight the uncertain field      |
| Low        | Require activity or unit selection |
| Unresolved | Do not save                        |

Default behaviour should be **confirmation before committing**. Later, frequent high-confidence commands may be auto-saved with a prominent undo option.

## Do not retain raw audio by default

Store only:

* Transcript.
* Parsed structured result.
* Parser confidence.
* User corrections.
* Recognition provider, where relevant.

Raw audio introduces additional privacy, storage, and consent requirements without adding much value for the core application.

---

# 10. Visualizer design

You need to decide what exactly the visualizer represents.

A useful model has three time horizons.

## Immediate state: today

Responds immediately to each activity:

* Orb gains or loses energy.
* Landscape becomes brighter or duller.
* Path moves upward or downward.
* Abstract shape becomes more ordered or disordered.

## Momentum state: recent days

Driven by a rolling seven-day or fourteen-day score:

* Direction of the path.
* Weather or background state.
* Overall vitality of the visual.
* Momentum arrow.

This should be based on a rolling average rather than lifetime cumulative points.

## Long-term state: consistency

Permanent milestones can reflect sustained behaviour:

* Weekly completion badges.
* New visual elements unlocked.
* Tree growth stages.
* Areas of a landscape restored.
* Historical streak records.

Do not use lifetime cumulative score as the main visual state. It creates two problems:

* Early behaviour can permanently distort the present.
* The number becomes monotonically larger and stops communicating current trajectory.

A good MVP visualizer could be much simpler:

```text
Today’s points → central energy indicator
Seven-day average → direction and intensity
Category balance → segments surrounding the indicator
```

A garden, landscape, or character-based world can be added after the underlying metrics are trusted.

---

# 11. Analysis model

## Daily calculations

For each day:

```text
Canonical quantity by activity
Activity score by rule version
Category totals
Positive contribution
Negative contribution
Net points
Number of events
Number of distinct activities
Logging-completeness state
Optional outcome values
```

## Trend calculations

Useful initial metrics:

* Seven-day average net impact.
* Seven-day positive contribution.
* Seven-day negative contribution.
* Activity frequency.
* Category consistency.
* Days meeting user-selected conditions.
* Comparison with the previous seven days.
* Highest-contributing activities.
* Most frequent score-reducing activities.

## Later outcome analysis

A lightweight daily check-in might ask:

```text
Mood: 1–5
Energy: 1–5
Focus: 1–5
Stress: 1–5
Overall satisfaction: 1–5
```

Later, the app might show:

> “On days when you logged at least 30 minutes of walking, your average energy rating was higher.”

That should be labelled as an association, not proof that the activity caused the outcome. You will also need minimum sample thresholds so the app does not generate conclusions from three or four days.

---

# 12. Recommended Android architecture

Based on your stated Android-first sequence, my default recommendation is:

* **Kotlin**
* **Jetpack Compose**
* **Room or another SQLite-backed local database**
* **Coroutines and Flow**
* **WorkManager for optional background synchronisation**
* **Android speech APIs behind a transcriber interface**
* **Pure Kotlin scoring and unit-conversion modules**

Jetpack Compose is Android’s recommended modern native UI toolkit. Android also publishes an offline-first application architecture, while WorkManager is designed for persistent background work that can survive app and device restarts. ([Android Developers][2])

## Suggested module boundaries

```text
app/
  feature/
    capture/
    progress/
    activity_catalog/
    settings/
    onboarding/

  domain/
    activity/
    units/
    scoring/
    analytics/
    outcomes/
    command_parsing/

  data/
    local/
    remote/
    repository/
    sync/

  platform/
    speech/
    notifications/
    permissions/
    export/

  core/
    time/
    errors/
    logging/
```

Important interfaces:

```text
ActivityRepository
ScoringRuleRepository
ActivityEventRepository
ScoreEngine
UnitConverter
DailyAggregator
InsightsEngine
CommandParser
SpeechTranscriber
TimeZoneProvider
SyncCoordinator
```

The `ScoreEngine`, `UnitConverter`, and `DailyAggregator` should have no dependency on Android UI, networking, or speech recognition.

---

# 13. Local-first versus cloud-first

This is one of your largest architectural decisions.

## Recommended personal MVP

Use the local database as the source of truth:

```text
User logs activity
→ Save locally immediately
→ Update analysis immediately
→ Optional synchronisation later
```

Advantages:

* Works without internet.
* No sign-up required.
* Lower privacy risk.
* Faster capture.
* Smaller initial backend.
* Easier iteration on the scoring model.

If your existing activity catalogue is in a remote database, download and cache it locally. Logging should not fail merely because the server is unavailable.

## Add cloud synchronisation when needed

Cloud becomes useful for:

* Multiple devices.
* Android-to-iOS migration.
* Backup and restoration.
* Remote administration of activity definitions.
* Shared or commercial accounts.
* Web dashboard.
* Cross-device analytics.

A sync-capable event should contain:

```text
client-generated UUID
created_at
updated_at
deleted_at
revision/version
device_id
sync_status
```

Recommended sync properties:

* Idempotent event uploads.
* Append or revise events rather than overwriting without history.
* Tombstones for deletions.
* Cursor-based incremental download.
* Versioned activity catalogue.
* Versioned scoring rules.
* Explicit conflict policy.
* Server-generated summaries treated as derived data.

Because you already work with FastAPI and Supabase, either could support this later. The capture flow should nevertheless remain local-first.

---

# 14. Preparing for iOS

There are three reasonable paths.

## Path A: Native Android now, share the domain later

* Kotlin and Compose Android MVP.
* Keep scoring, units, data models, and analytics platform-neutral.
* Move those modules into Kotlin Multiplatform when starting iOS.
* Build iOS UI with SwiftUI or Compose Multiplatform.

Kotlin Multiplatform supports sharing business logic across Android and iOS, and Compose Multiplatform is currently described by its official documentation as stable for Android and iOS. ([Kotlin][3])

## Path B: Flutter from the beginning

Choose Flutter when:

* iOS is expected soon.
* A single shared UI codebase is a major priority.
* You are comfortable with Dart.
* You accept writing native Kotlin or Swift bridges for specialised platform features.

Flutter officially supports Android and iOS and provides platform channels for Kotlin/Java and Swift/Objective-C integration. ([Flutter Documentation][4])

## Path C: Two fully native applications

Best native fidelity, but the most implementation work.

### My recommendation

For an Android-only validation phase:

> **Native Kotlin/Compose, with the entire domain layer designed to be KMP-compatible.**

Do not start by sharing the UI. First prove that the logging and scoring model is useful.

---

# 15. Recommended MVP boundary

## Include in MVP

| Feature            | MVP behaviour                                 |
| ------------------ | --------------------------------------------- |
| Platform           | Android                                       |
| Users              | One local user                                |
| Activity catalogue | Predefined activities stored locally          |
| Categories         | Approximately 4–7                             |
| Measurement types  | Count, duration, distance, occurrence         |
| Rule types         | Fixed, linear, capped linear, threshold       |
| Manual entry       | Search, favourites, quantity, unit, date/time |
| Text command       | Free-text structured command                  |
| Voice              | Push-to-talk transcription and confirmation   |
| Event management   | Edit, delete, undo                            |
| Analysis           | Today plus seven-day trend                    |
| Visualizer         | Simple momentum/energy representation         |
| Storage            | Offline local database                        |
| Export             | JSON or CSV                                   |
| Privacy            | No raw-audio retention                        |
| Rule history       | Versioned future-only scoring changes         |

## Exclude from MVP

* Always-listening voice agent.
* Automatically detected activities.
* Health Connect.
* Apple Health.
* Wearables.
* Social features.
* Leaderboards.
* AI coaching.
* AI-generated health recommendations.
* Predictive life forecasts.
* Fully custom formula editor.
* Complex correlations.
* Multiple accounts.
* Cloud synchronisation unless absolutely required.
* Public marketplace of scoring templates.
* Gamified currency or purchases.

---

# 16. Major edge cases

## Activity and unit edge cases

| Edge case                                         | Required policy                                                    |
| ------------------------------------------------- | ------------------------------------------------------------------ |
| User enters zero                                  | Reject or treat as cancellation                                    |
| User enters a negative quantity                   | Reject; direction comes from the rule                              |
| Decimal count such as 1.5 apples                  | Decide whether that activity permits fractional count              |
| Unsupported unit                                  | Offer only units with the correct dimension                        |
| “Walked 30 minutes” for a distance-based activity | Ask for distance or support a separate duration-based rule         |
| Very large quantity                               | Warn and require confirmation                                      |
| Duplicate activity names                          | Use stable IDs and category context                                |
| Activity is later deactivated                     | Preserve historical events; hide it from new-entry search          |
| Unit conversion changes                           | Version conversion or preserve canonical quantities                |
| “One glass” varies in volume                      | Use an activity-specific configured volume                         |
| Imported activity has two measurements            | Select a primary scoring measurement and retain secondary metadata |
| User logs one session in multiple parts           | Aggregate before applying nonlinear rules                          |

## Voice and text edge cases

| Edge case                               | Required behaviour                                                        |
| --------------------------------------- | ------------------------------------------------------------------------- |
| “I walked” without quantity             | Ask for quantity                                                          |
| “I had two” without activity            | Ask which activity                                                        |
| “A couple of apples”                    | Resolve to two only when user permits natural-number interpretation       |
| “Some water”                            | Require quantity or configured quick unit                                 |
| Multiple activities in one sentence     | Split into multiple pending events                                        |
| Speech recognises “reels” as “reals”    | Use activity aliases and contextual matching                              |
| User corrects the previous statement    | Modify the pending event, not create another                              |
| User says “undo” after saving           | Delete or reverse the latest eligible event                               |
| Microphone permission denied            | Fall back to text/manual mode                                             |
| Recognition service unavailable         | Fall back without blocking the app                                        |
| No network and no on-device recognition | Explain that voice is unavailable while manual logging remains functional |
| User stops speaking halfway             | Show partial transcript without saving                                    |
| Low-confidence activity match           | Require selection                                                         |
| Same voice command submitted twice      | Use a client request ID or duplicate detection                            |
| Multilingual speech                     | Explicitly define supported languages and unit aliases                    |
| Background noise                        | Do not auto-save uncertain parses                                         |
| Offensive or unrelated speech           | Treat it as unsupported input, not an activity                            |
| “Yesterday” near midnight               | Resolve using the device’s current timezone and show the date explicitly  |

## Time edge cases

| Edge case                                                   | Required policy                                              |
| ----------------------------------------------------------- | ------------------------------------------------------------ |
| Backdated activity                                          | Allow within a configured range                              |
| Future activity                                             | Reject or treat as a planned activity, not a completed event |
| Travel across timezones                                     | Store timestamp, timezone ID, and offset                     |
| Daylight-saving transition                                  | Use timezone-aware timestamps                                |
| Activity crosses midnight                                   | Assign by start time or split duration; choose one policy    |
| Sleep spans two dates                                       | Use a dedicated interval model                               |
| User edits the date                                         | Recalculate both affected days                               |
| Device clock is wrong                                       | Preserve server receipt time separately when sync exists     |
| Week starts Monday versus Sunday                            | User or locale setting                                       |
| Partial current day compared with completed historical days | Mark comparison as provisional                               |

## Scoring edge cases

| Edge case                                 | Required policy                                            |
| ----------------------------------------- | ---------------------------------------------------------- |
| One event is split into several           | Score daily aggregate                                      |
| Activity reaches daily cap                | Display marginal contribution as zero after cap            |
| Activity has negative cap                 | Prevent unbounded negative totals                          |
| User edits quantity                       | Recompute the entire affected activity/day                 |
| User deletes event                        | Recompute affected summaries                               |
| Rule changes                              | Apply versioned policy                                     |
| Category changes                          | Decide whether history uses old or current category        |
| A positive category offsets all negatives | Add category caps or balance metrics                       |
| Rounding differs by unit                  | Convert first, round only at final score stage             |
| Score becomes negative                    | Allow it, but present without moral language               |
| No events                                 | Show no data rather than an assumed neutral score          |
| User logs only positive actions           | Show logging completeness; do not imply objective accuracy |
| Threshold activity logged multiple times  | Calculate threshold against aggregate quantity             |
| Out-of-range target                       | Define both under-target and over-target behaviour         |
| Conflicting rules                         | Validate activity configuration before activation          |

## Data and synchronisation edge cases

| Edge case                            | Required policy                                        |
| ------------------------------------ | ------------------------------------------------------ |
| App is killed while saving           | Use transactional local writes                         |
| Device goes offline                  | Queue sync; preserve full local functionality          |
| Same event edited on two devices     | Use revision comparison and conflict handling          |
| App is reinstalled                   | Restore only when backup or account sync exists        |
| Catalogue changes remotely           | Version and migrate definitions                        |
| Scoring rule is unavailable locally  | Do not silently calculate using another rule           |
| Partial sync succeeds                | Track per-record sync state                            |
| Event upload retried                 | Idempotent UUID-based upsert                           |
| User deletes an event offline        | Sync a tombstone                                       |
| User deletes account                 | Delete remote data and explain local-data behaviour    |
| Database migration fails             | Back up before migration and fail safely               |
| Daily summary is stale               | Recompute from events                                  |
| Imported data duplicates manual logs | Detect overlap by source, time, activity, and quantity |
| Device storage is full               | Show failure before claiming the event was saved       |

## Analysis edge cases

| Edge case                                 | Required policy                                                      |
| ----------------------------------------- | -------------------------------------------------------------------- |
| One extreme event distorts the chart      | Use reasonable chart domains or annotate outliers                    |
| Sparse data                               | Suppress strong insights                                             |
| Current day is incomplete                 | Label it provisional                                                 |
| User backfills several old days           | Recalculate affected trends                                          |
| Activity renamed                          | Preserve stable ID; display current or historical label consistently |
| Category weights change                   | Version or clearly recalculate                                       |
| Seven-day window contains incomplete days | Distinguish them                                                     |
| No negative activities are recorded       | Do not imply there were none                                         |
| Correlation based on tiny sample          | Require a minimum sample size                                        |
| Outcome rating submitted before day ends  | Allow later update                                                   |
| User’s routine changes fundamentally      | Compare with recent personal baseline, not all-time average          |

## Psychological and product-safety edge cases

| Risk                                                | Mitigation                                                          |
| --------------------------------------------------- | ------------------------------------------------------------------- |
| User treats score as personal worth                 | Use “impact,” “alignment,” and “momentum,” not moral language       |
| Negative spiral after a poor day                    | Emphasise trend and recoverability                                  |
| Food or exercise tracking becomes obsessive         | Allow categories and scores to be hidden or disabled                |
| User maximises points rather than wellbeing         | Add caps, category balance, and diminishing returns                 |
| Excessive exercise always receives positive points  | Support safe caps and user-defined limits                           |
| App makes medical claims                            | Position it as wellness/self-reflection, not diagnosis or treatment |
| One missed day destroys a streak                    | Prefer flexible consistency metrics                                 |
| Red and green are the only status signals           | Use icons, labels, and shapes for accessibility                     |
| Score animation becomes manipulative                | Keep feedback informative rather than casino-like                   |
| User cannot physically perform suggested activities | Make all activities and targets configurable                        |
| Negative activity has a legitimate context          | Allow variants, notes, or neutral classification                    |
| Compulsive logging becomes burdensome               | Support quick-add, batch logging, and optional reminders            |

---

# 17. Privacy and platform-policy considerations

Activity logs can become highly sensitive, especially when they cover food, sleep, mental wellbeing, substances, relationships, productivity, or medical behaviour.

Default privacy posture:

* Local-first storage.
* No raw voice retention.
* Encryption in transit for any cloud synchronisation.
* Authentication before accessing cloud data.
* Minimal analytics SDKs.
* No sale or advertising use of sensitive activity data.
* User-accessible export.
* User-accessible deletion.
* Clear disclosure when transcription is processed remotely.
* Request microphone permission only at the moment the user activates voice.
* Do not request location, health, motion, or background permissions until a concrete feature needs them.

Android’s privacy guidance emphasises control, transparency, and data minimisation when requesting permissions. ([Android Developers][5])

Because this application involves movement, food, wellbeing, or other health-adjacent behaviour, a public Google Play release may fall within health-related policy requirements. Google currently requires developers to complete the Health apps declaration, and apps with health-related functionality must provide appropriate privacy disclosures and policies. ([Google Help][6])

If you later integrate Apple HealthKit, HealthKit requires fine-grained user permission for individual data types. ([Apple Developer][7])

---

# 18. Decisions you need to make

The following are the primary product blockers. Recommended defaults are included.

| Decision            | Question                                                      | Recommended MVP default                                       |
| ------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| Audience            | Is this initially only for you or for public users?           | Single local user                                             |
| Product claim       | Is this an objective health score or personal-priority score? | Personal alignment score                                      |
| Activity catalogue  | Fixed catalogue or user-created activities?                   | Fixed seed catalogue with hidden developer configuration      |
| Scoring ownership   | Who decides whether walking is +10 or +20?                    | User-configured or explicitly predefined, never AI-generated  |
| Negative activities | Must users record them manually?                              | Yes, with favourites and very low-friction entry              |
| Measurement         | Can one activity accept multiple dimensions?                  | One primary dimension per activity                            |
| Fractions           | Can count-based activities accept decimals?                   | Configurable per activity                                     |
| Scoring granularity | Score per event or daily aggregate?                           | Daily aggregate                                               |
| Caps                | Can positive and negative scores be unlimited?                | No; activity and category caps                                |
| Rule updates        | Do changes rewrite history?                                   | Future-only by default                                        |
| Overall score       | One number or category-aware model?                           | Net points plus categories                                    |
| Missing data        | Does no log mean zero?                                        | No; explicit no-data state                                    |
| Voice saving        | Automatically save or confirm?                                | Confirm before saving                                         |
| Voice provider      | On-device, platform service, or cloud?                        | Platform recogniser first, cloud fallback only when disclosed |
| Raw audio           | Is audio stored?                                              | No                                                            |
| Outcomes            | Will mood, energy, and focus be recorded?                     | Optional daily check-in after core MVP                        |
| Visual metaphor     | Garden, character, landscape, or abstract indicator?          | Abstract momentum indicator first                             |
| Storage             | Local database or remote database?                            | Local-first                                                   |
| Account             | Is authentication required?                                   | No account in first personal MVP                              |
| Synchronisation     | Must multiple devices work immediately?                       | No                                                            |
| iOS timing          | Is iOS expected immediately after Android?                    | Validate Android first                                        |
| Health integrations | Should steps and workouts be imported automatically?          | Later phase                                                   |
| Reminders           | Should the app prompt for activities?                         | End-of-day reminder only, later                               |
| Editing             | Can users freely edit old days?                               | Yes, with recalculation                                       |
| Export              | Can users retrieve all records?                               | Yes, JSON or CSV                                              |
| Commercial model    | Is the product eventually subscription, ads, or private tool? | Resolve before adding cloud or sensitive third-party SDKs     |

---

# 19. Suggested implementation phases

## Phase 0 — Validate the scoring model

Before building the application:

* Define approximately 20 activities.
* Assign categories.
* Assign measurement dimensions.
* Define initial rule types.
* Simulate at least 30 representative days.
* Test whether one easy activity can game the total.
* Test whether bad days become excessively punitive.
* Test caps and diminishing returns.
* Decide how missing days appear.

Deliverable: activity catalogue plus scoring simulator.

## Phase 1 — Domain and persistence

Build:

* Activity definitions.
* Units and conversions.
* Rule versions.
* Activity events.
* Deterministic score engine.
* Daily aggregation.
* Local database.
* Data migrations.

Critical invariants to test:

```text
1 km equals two 500 m entries under a linear rule.
Splitting an event does not bypass daily caps.
Deleting an event reverses its contribution.
Editing an event recalculates affected days.
A new scoring rule does not silently rewrite history.
Equivalent units produce equivalent scores.
```

## Phase 2 — Manual capture

Build:

* Home screen.
* Searchable activity selector.
* Dynamic quantity controls.
* Quick activities.
* Event confirmation.
* Recent event feed.
* Edit, delete, and undo.
* Backdated logging.

## Phase 3 — Progress screen

Build:

* Daily total.
* Category breakdown.
* Activity timeline.
* Seven-day trend.
* Top contributors and reducers.
* Missing-data state.
* Simple visual momentum indicator.

## Phase 4 — Text and voice commands

Build:

* Text-command parser.
* Speech-to-text adapter.
* Alias resolution.
* Quantity and unit extraction.
* Date/time extraction.
* Multiple-activity commands.
* Confidence handling.
* Correction and undo commands.

## Phase 5 — Hardening

Build:

* Export.
* Backup strategy.
* Accessibility.
* Privacy disclosures.
* Database migration safeguards.
* Performance checks.
* Edge-case handling.
* Store-policy preparation.

## Phase 6 — Outcome tracking and better analysis

Add:

* Daily mood, energy, focus, and satisfaction check-in.
* Minimum-sample insight rules.
* Activity/outcome association analysis.
* Comparison against personal baselines.
* Lagged comparisons where appropriate.

## Phase 7 — Cross-device and iOS

Add:

* Authentication.
* Remote synchronisation.
* Conflict handling.
* Android-to-iOS migration.
* Shared Kotlin domain or cross-platform implementation.
* Health Connect and HealthKit integrations where justified.

---

# 20. Recommended default MVP specification

The strongest first version would be:

> An offline-first Android app with two primary tabs. The Log tab supports searchable manual entry, typed commands, and push-to-talk voice commands. Every activity has one canonical measurement dimension and a versioned deterministic scoring rule. Events are stored locally, aggregated by day, and shown as net impact points, category contributions, and seven-day momentum. The Progress tab explains what influenced each day. The product describes alignment with personal priorities rather than claiming to calculate objective life quality.

The most important next artifact is **not a wireframe**. It is a scoring catalogue containing every initial activity, its units, aliases, category, rule type, rule parameters, daily cap, and examples. Simulating that catalogue against several weeks of fictional behaviour will expose most of the product’s fundamental problems before implementation begins.

[1]: https://developer.android.com/reference/kotlin/android/speech/SpeechRecognizer?utm_source=chatgpt.com "SpeechRecognizer | API reference"
[2]: https://developer.android.com/compose?utm_source=chatgpt.com "Jetpack Compose UI App Development Toolkit"
[3]: https://kotlinlang.org/multiplatform/?utm_source=chatgpt.com "Kotlin Multiplatform – Build Cross-Platform Apps"
[4]: https://docs.flutter.dev/reference/supported-platforms?utm_source=chatgpt.com "Supported deployment platforms"
[5]: https://developer.android.com/guide/topics/permissions/overview?utm_source=chatgpt.com "Permissions on Android | Privacy"
[6]: https://support.google.com/googleplay/android-developer/answer/14738291?hl=en&utm_source=chatgpt.com "Provide information for the Health apps declaration form"
[7]: https://developer.apple.com/documentation/healthkit?utm_source=chatgpt.com "HealthKit | Apple Developer Documentation"
