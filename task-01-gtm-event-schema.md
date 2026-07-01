# OrthoNow GA4 + GTM Tracking Plan — Task 1: Event Schema & Booking Funnel Instrumentation

This plan rebuilds OrthoNow's measurement layer from pageviews-only to a full event model: every revenue-bearing interaction is captured via GTM, the 3-step booking form is instrumented for step-level drop-off (entry *and* exit at every step), and a single high-intent event is promoted to a Google Ads conversion to feed Smart Bidding. The hard part — and the part most plans get wrong — is that GTM cannot see inside a multi-step form or inside a cross-origin widget iframe, so this document is explicit about where the front-end developer must push to the `dataLayer` and where GTM merely listens.

A terminology note used throughout: **GA4 has "Key Events"** (the feature formerly called "GA4 conversions"); **Google Ads has "conversion actions."** A GA4 Key Event imported into Google Ads *becomes* a Google Ads conversion action. I use those terms precisely below.

## Complete GTM Event Schema

| Event Name | Trigger Type (GTM) | Key Parameters (min 3) | GA4 Report / Audience |
|---|---|---|---|
| `page_view` | Page View (built-in, fires on every load) | `page_path`, `page_title`, `clinic_city` (Bengaluru/Hyderabad/Chennai, from URL) | Baseline traffic report; foundation for all Explorations |
| `booking_form_start` | Custom Event → `booking_form_start` (dataLayer push on Step 1 render) | `clinic_location`, `specialty`, `entry_source` | Funnel Exploration entry step; Audience: "Started but didn't book" for remarketing |
| `booking_step_view` | Custom Event → `booking_step_view` (dataLayer push on each step *render*) | `step_number` (1/2/3), `step_name`, `clinic_location` | Funnel Exploration **step-entry** rows — measures who *reached* each step (incl. the confirm screen) |
| `booking_step_complete` | Custom Event → `booking_step_complete` (umbrella; one push per validated step *exit*) | `step_number` (1/2/3), `step_name`, `clinic_location` | Funnel Exploration **step-exit** rows; step-to-step drop-off analysis |
| `booking_confirmed` | Custom Event → `booking_confirmed` (dataLayer push on confirmation render) | `booking_id`, `clinic_location`, `specialty`, `preferred_date_set` | **GA4 Key Event**; imported to Google Ads (primary conversion action); Audience: "Booked" (suppression list) |
| `booking_form_error` | Custom Event → `form_validation_error` (dataLayer push on validation fail) | `step_number`, `error_field` (phone/name/date), `error_message` | Friction report; diagnoses step-2 drop-off (invalid phone is the usual culprit) |
| `call_now_click` | Click - Just Links, condition `Click URL contains "tel:"` (covers homepage, 9 location pages, landing page in one trigger) | `cta_location` (homepage/landing/location_page), `clinic_location` (with `"none"`/`"multi"` fallback off-clinic pages), `phone_number_clicked` | **Key Event** (high-intent micro-conversion); Audience: "Callers" for call-asset bidding |
| `whatsapp_widget_click` | **Anchor widgets:** Click - All Elements, condition `Click URL contains "wa.me"`. **Iframe widgets:** Custom Event → `whatsapp_widget_click` (dataLayer push from front-end/vendor `postMessage` — GTM click triggers cannot see inside a cross-origin iframe) | `cta_location`, `clinic_location`, `widget_type` (anchor/iframe) | **Key Event**; Audience: "WhatsApp leads" for CRM/remarketing |
| `patient_guide_form_view` | Element Visibility, on the gated form container (`#guide-gate`), fire once per page | `form_id` (patient_guide), `page_path`, `clinic_city` | Funnel Exploration step 1 of guide funnel; lead-gen interest |
| `patient_guide_download` | Custom Event → `patient_guide_download` (dataLayer push **only after the name+phone gate validates** and the PDF is served — not a GTM click) | `file_name`, `name_provided` (boolean), `phone_provided` (boolean), `clinic_city` | **Key Event** (lead capture); Audience: "Guide leads" for nurture remarketing |
| `clinic_location_view` | Page View / DOM Ready, condition `Page Path matches RegEx ^/clinics/` | `clinic_location` (1 of 9), `clinic_city`, `page_path` | Per-clinic performance report (breakdown dimension `clinic_location`); local-intent Audience |
| `blog_scroll_depth` | Scroll Depth (vertical, thresholds 25/50/75/90), **trigger condition `Page Path matches RegEx ^/blog/`** so it does not fire site-wide | `scroll_percentage` (25/50/75/90), `page_path`, `article_category` (DLV pushed by the page / derived from a body-class CSS selector) | Content engagement report; Audience: "Engaged readers (75%+)" for top-of-funnel remarketing |

Notes that matter in practice:
- `clinic_city` / `clinic_location` are set as **Data Layer Variables** (or derived from the URL via a Custom JS / RegEx Table variable) so a single trigger serves all 9 location pages — you do not build 9 tags.
- Every Custom Event trigger above listens for a `dataLayer.push` that the **front-end must emit**; the built-in triggers (Page View, Click, Scroll Depth, Element Visibility) are the only ones GTM can fire on its own — and even those have blind spots (see WhatsApp iframe row).
- **Enhanced Measurement overlap:** GA4 Enhanced Measurement already fires a native `scroll` event at 90% site-wide. To avoid double-counting and a noisy report, our custom event is named distinctly (`blog_scroll_depth`) **and** scoped to `/blog/` — and I'd disable the native `scroll` Enhanced Measurement toggle (or simply ignore it in reporting) so blog engagement is read from one source of truth.
- All `*_click` events and the two downloads/confirms are marked as **Key Events** in GA4 (Admin → Events → toggle "Mark as key event"), which is the prerequisite for importing them into Google Ads.

### Custom dimension registration (mandatory — reporting is non-functional without it)

No event parameter is usable in any Exploration, Breakdown, Audience, or Funnel step-condition until it is registered under **GA4 Admin → Custom definitions**. Event-scoped text dimensions are capped at **50**, there is **~24–48h** before data surfaces, and there is **no backfill** of data collected before registration — so this is done on day one. Register at minimum:

| Parameter | Registered as | Scope | Used by |
|---|---|---|---|
| `step_number` | Custom dimension (text) | Event | Funnel step conditions (`= 1/2/3`), drop-off filters |
| `step_name` | Custom dimension | Event | Funnel readability, breakdowns |
| `clinic_location` | Custom dimension | Event | Per-clinic breakdown; Audiences |
| `clinic_city` | Custom dimension | Event | City roll-up reports |
| `specialty` | Custom dimension | Event | Demand analysis, Audiences |
| `entry_source` | Custom dimension | Event | Funnel quality by channel (see caveat below) |
| `cta_location` | Custom dimension | Event | Call/WhatsApp placement analysis |
| `error_field` | Custom dimension | Event | Form-friction diagnosis |
| `scroll_percentage` | Custom dimension | Event | Engagement thresholds |
| `phone_provided` / `name_provided` / `preferred_date_set` | Custom dimension (text "true"/"false") | Event | Gate/quality filters |

`step_number` is registered as an **event-scoped custom dimension** (GA4 surfaces numeric event params as text-valued dimensions once registered); the Funnel conditions `step_number = 1/2/3` only resolve against that registered dimension. If you ever need to sum/aggregate it, register a parallel **custom metric** — but for funnel *filtering*, the custom dimension is what's required.

## Booking Funnel: Step-Level Drop-off Tracking

The 3-step booking form is a single-page UI (steps swap without a full page reload), so **GTM has zero native visibility** into which step a user is on. Each step transition must be announced by a `dataLayer.push()` from the page, and GTM fires a **Custom Event trigger** that matches the `event` key of that push. GTM listens; it does not generate these.

A key design decision driven by review: we fire **both a step-*view* event (on render/entry) and a step-*complete* event (on validated exit).** Without the view event, a user who *reaches* the Step 3 confirm screen and bails before confirming produces **no event at all**, and "didn't reach confirm" silently merges with "reached confirm but abandoned it." Tracking entry *and* exit makes every gap measurable, including the final confirm-screen abandonment.

### The Custom Event triggers

| Fires when | GTM trigger | Matches dataLayer `event` value |
|---|---|---|
| User lands on / opens Step 1 | Custom Event | `booking_form_start` |
| Any step screen renders (entry) | Custom Event | `booking_step_view` (filter `step_number` in the Exploration) |
| User completes a step and advances (validated exit) | Custom Event | `booking_step_complete` (filter `step_number` in the Exploration) |
| A step's validation fails | Custom Event | `form_validation_error` |
| Booking confirmation screen renders | Custom Event | `booking_confirmed` |

Each trigger references Data Layer Variables (`dlv.step_number`, `dlv.clinic_location`, `dlv.specialty`, `dlv.booking_id`, etc.) configured under Variables → User-Defined. As established above, the same DLV names must also be registered as **custom dimensions** for them to appear in Explorations.

### The actual dataLayer pushes (real JSON)

These are the exact payloads the front-end developer implements via `window.dataLayer.push({ … })`. (`dataLayer.push` takes a JS object, not a JSON string — the objects below are shown in JSON for unambiguous keys/types.) `{{...}}` placeholders denote values read from page state at runtime — they are the values the dev injects, **not** GTM variables.

**On form start (Step 1 rendered):**
```json
{
  "event": "booking_form_start",
  "step_number": 1,
  "step_name": "select_clinic_specialty",
  "clinic_location": "{{selected_clinic}}",
  "specialty": "{{selected_specialty}}"
}
```

**On each step render (entry signal — fires for steps 1, 2, and 3):**
```json
{
  "event": "booking_step_view",
  "step_number": 2,
  "step_name": "enter_contact_details",
  "clinic_location": "{{selected_clinic}}",
  "specialty": "{{selected_specialty}}"
}
```

**On Step 1 complete (location + specialty chosen, user clicks Next, validation passed):**
```json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "select_clinic_specialty",
  "clinic_location": "{{selected_clinic}}",
  "specialty": "{{selected_specialty}}"
}
```

**On Step 2 complete (name/phone/preferred date entered, validation passed, user clicks Next):**
```json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "enter_contact_details",
  "clinic_location": "{{selected_clinic}}",
  "specialty": "{{selected_specialty}}",
  "preferred_date_set": true,
  "phone_provided": true
}
```

**On Step 3 complete (user clicks "Confirm", validation passed — fired immediately before the confirmation render):**
```json
{
  "event": "booking_step_complete",
  "step_number": 3,
  "step_name": "confirm_booking",
  "clinic_location": "{{selected_clinic}}",
  "specialty": "{{selected_specialty}}"
}
```

**On booking confirmed (confirmation screen renders with a booking ID):**
```json
{
  "event": "booking_confirmed",
  "step_number": 3,
  "step_name": "confirm_booking",
  "clinic_location": "{{selected_clinic}}",
  "specialty": "{{selected_specialty}}",
  "preferred_date_set": true,
  "booking_id": "{{booking_id}}",
  "transaction_id": "{{booking_id}}"
}
```

`transaction_id` mirrors `booking_id` and exists for **conversion de-duplication** on the Google Ads import (and is the hook if OrthoNow later attaches an estimated booking value). If a monetary value per booking is agreed, add `"value"` and `"currency": "INR"` here.

**dataLayer hygiene (do this, don't treat it as optional):** because `clinic_location`, `specialty`, `booking_id`, and `transaction_id` persist on the `dataLayer` after a push, a subsequent funnel started in the same session without a reload will inherit stale values. After `booking_confirmed`, push a reset so identifiers don't leak forward:
```json
{ "event": "booking_reset", "clinic_location": null, "specialty": null, "booking_id": null, "transaction_id": null }
```

### Building the GA4 Funnel Exploration

- **Closed funnel, session-scoped.** Use a **closed** funnel so a user is counted at a step only if they completed the prior steps **in order, within the funnel's scope**. Because OrthoNow's booking is a single-visit flow, scope the exploration to **session** — this is the correct and explicit choice. The trade-off to state plainly: a closed, session-scoped funnel will **systematically under-report any booking that spans two sessions** (user starts today, confirms tomorrow). That's an acceptable, accurate trade for a flow designed to complete in one sitting; if cross-session bookings prove material, switch the scope to **user**. (An *open* funnel is wrong here because it would let sessions register at a later step without the earlier ordered events, inflating the bottom of the funnel and hiding true abandonment.)
- **Ordered steps** (Explore → Funnel exploration → Steps) — now mapped to true step *entry/exit* events, not the broken "form_start = step1, step_complete#1 = step2" shift from the prior draft:
  1. Step 1 — `booking_form_start` (or `booking_step_view` AND `step_number = 1`)
  2. Step 2 — `booking_step_view` AND `step_number = 2`  *(reached contact details)*
  3. Step 3 — `booking_step_view` AND `step_number = 3`  *(reached the confirm screen)*
  4. Step 4 — `booking_confirmed`  *(actually confirmed)*
  This makes "Step 2 abandonment" literally mean *reached contact details and left* and exposes the final **reached-confirm-but-didn't-confirm** gap (Step 3 → Step 4) that was invisible before. If you instead want to measure *validated exits*, build a parallel exploration on `booking_step_complete` per `step_number`; keeping the primary funnel on entry events is what makes drop-off attributable to a specific screen.
- **Reading drop-off:** GA4 shows users entering each step and the **Abandonment rate** between steps. Bottom-of-funnel completion (`booking_confirmed` ÷ `booking_form_start`) is the true booking conversion — expect it to expose where the 2.1% landing-page rate bleeds (typically the Step 1 → Step 2 jump, where users hit the phone/date fields).
- **Breakdown by `clinic_location`** (registered as a custom dimension): drop it into the Breakdown slot to see which of the 9 clinics has the worst Step 2 abandonment — isolating a global form problem from a single clinic's UX/demand.
- Add `entry_source` as a secondary breakdown to compare channel funnel quality (see the caveat under "JSON/realism" about not letting it conflict with GA4's own attribution).

### Who writes the dataLayer push?

**Plainly: GTM cannot natively observe multi-step form state.** There is no built-in trigger that knows a user moved from Step 1 to Step 2 inside a JS-driven form — no page load happens, no URL changes, and a generic click trigger can't distinguish a valid "Next" from a rejected one. The **front-end developer must implement the `window.dataLayer.push()` calls** at the correct lifecycle moments, and GTM only consumes them through the Custom Event triggers above. GTM is the listener; the application code is the source of truth for funnel state. (The same ownership applies to the WhatsApp **iframe** widget and the **name+phone gated** guide download — both are dev-emitted pushes, not GTM-native captures.)

**Exact brief handed to the front-end dev — implement Step 2 tracking:**

> **Event:** Push `booking_step_complete` with `step_number: 2`. (Step 2's *entry* is already covered by the `booking_step_view` push fired when Step 2 renders — this brief is the *exit*.)
>
> **Params (exact keys/types):**
> `event` (string, `"booking_step_complete"`), `step_number` (number, `2`), `step_name` (string, `"enter_contact_details"`), `clinic_location` (string, from Step 1 selection), `specialty` (string, from Step 1 selection), `preferred_date_set` (boolean — `true` only if the user actually picked a date, not the placeholder), `phone_provided` (boolean — `true` once a non-empty, format-valid phone is captured).
>
> **When to fire:** Exactly once, on the **successful** transition from Step 2 to Step 3 — i.e., after client-side validation passes and immediately before/as Step 3 renders (which itself emits `booking_step_view` `step_number:3`). Do **not** fire on the raw click of "Next"; fire only after validation resolves true.
>
> **Where in the code:** In the Step-2 submit/validation success handler (the same callback that advances the wizard to Step 3), after ensuring `window.dataLayer = window.dataLayer || []`. Push synchronously before the Step-3 render so the event and the UI state stay consistent.
>
> **Edge cases — handle all four:**
> 1. **Validation failure:** do NOT push `booking_step_complete`. Instead push `form_validation_error` with `step_number: 2` and `error_field` so we can measure why Step 2 leaks.
> 2. **Back-navigation:** if the user goes Step 2 → Step 1 → Step 2 → Next, fire `booking_step_view` again on each Step 2 re-render, but push `booking_step_complete` only on the forward, validated transition. Guard re-submits without changes with a `step2Completed` flag if double-counting is a concern; otherwise count each genuine forward completion (the closed funnel handles re-entry sensibly).
> 3. **Double-click / rapid submit:** debounce so a single transition emits exactly one `booking_step_complete`.
> 4. **Autofill / programmatic value set:** evaluate `phone_provided` / `preferred_date_set` from the actual field values at push time, not from change-event side effects, so browser autofill is captured correctly.
>
> **Acceptance check:** In GTM Preview, advancing Step 2 → Step 3 must show one `booking_step_complete` (`step_number=2`, both booleans correctly resolved) followed by one `booking_step_view` (`step_number=3`); a failed validation must show `form_validation_error` and **no** step-complete event.

## Google Ads Conversion Import

**Primary Google Ads conversion action: `booking_confirmed`.**

This is the macro-conversion closest to revenue — a confirmed appointment is the actual business outcome OrthoNow is paying ads to produce. Smart Bidding (Maximize Conversions / Target CPA / tROAS) optimizes toward whatever you import as the **Primary action**, so importing a true booking teaches the algorithm to chase patients who actually book, not patients who merely poke the page.

**Why not the alternatives:**
- `call_now_click` and `whatsapp_widget_click` are higher **volume** and tempting for faster Smart Bidding signal, but they're **micro-conversions** — a click is an intent signal, not a booked patient. Optimizing to them inflates cheap clicks and drifts spend away from revenue. Valuable, but as **Secondary** actions.
- `booking_form_start` has the most volume of all but the weakest revenue proximity — optimizing to it rewards form-openers who abandon, exactly the behaviour we're fixing.
- `patient_guide_download` is a lead-gen micro-conversion (nurture), not a booking — wrong macro target for booking-focused campaigns.

So: **proximity-to-revenue wins over raw volume for the primary**, with the explicit acknowledgement that volume matters for Smart Bidding to learn.

**Import path (exact, current GA4 → Google Ads flow):**
1. In **GA4** → Admin → Events → mark `booking_confirmed` as a **Key Event**. (This is the GA4-side object; it becomes a Google Ads *conversion action* only after import.)
2. **Link Google Ads** to the GA4 property: GA4 Admin → Product Links → Google Ads Links → link the OrthoNow Ads account (auto-tagging on).
3. In **Google Ads** → Goals → **Conversions** → **+ New conversion action** → **Import** → **Google Analytics 4 properties** → select the **`booking_confirmed` Key Event** from the list → Import. (You select the *key-event name*, not a data-stream "Web" type — the platform/stream and the conversion selection are different things.)
4. In the campaign's **conversion goals**, set `booking_confirmed` as a **Primary action** (it bids). Set `call_now_click` / `whatsapp_widget_click` as **Secondary actions** — Secondary actions still **report** but **do not influence bidding**. (Note: "Secondary" is *not* the same as the old "observation"; there is no separate "observation-only conversion" setting — the Primary/Secondary toggle at the conversion-goal level is the control.)

**Volume caveat & de-duplication:** at a 2.1% landing-page conversion rate, `booking_confirmed` volume will likely sit **below the ~15 conversions / 30 days per campaign** that Smart Bidding wants to exit the learning phase reliably. Mitigations: (a) keep `booking_confirmed` as the single **Primary**; (b) add `call_now_click` (and optionally `whatsapp_widget_click`) as **Secondary** actions to enrich signal and monitor assisted intent; (c) if a campaign is starved, temporarily run Maximize Conversions on a **combined high-intent goal** (calls + WhatsApp + bookings) until booking volume crosses the learning threshold, then tighten back to bookings-led tCPA. The `transaction_id` carried on `booking_confirmed` provides **conversion de-duplication** so a single booking can't be counted twice across GA4 and any future direct/offline import. The strategic point: optimize toward the booking, but don't starve the bidder while booking volume is still thin.