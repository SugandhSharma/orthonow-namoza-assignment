# Loom Walkthrough Script (max 8 min) — Namoza Developer Assignment

**Format required:** No slides. Screen-share your actual work. Structure: GTM schema (2 min) →
live landing-page dataLayer demo (3 min) → integration architecture (3 min).

**Before you record:** have three tabs ready — (1) `task-01-gtm-event-schema.md` rendered on GitHub,
(2) the live landing page with **DevTools Console open**, (3) `task-03-integration-design.md`.
Speak to your decisions, not the obvious.

---

## 0:00–0:20 — Intro
> "Hi, I'm Sugandh Sharma. This is my submission for the OrthoNow account — GTM event schema, the rebuilt
> consultation landing page, and the CRM integration design. I'll show the actual repo and a live
> demo of the form firing the dataLayer push. Let's go."

## 0:20–2:20 — Task 1: GTM Event Schema (show the markdown)
- Scroll the **event schema table**: "Every revenue interaction is here — booking funnel, Call Now,
  WhatsApp, the gated patient guide, the 9 clinic pages, blog scroll depth. Each event has ≥3
  parameters and a GA4 destination — a Key Event, a Funnel step, or a remarketing Audience."
- Jump to the **Booking Funnel** section — this is the part that matters:
  > "The 3-step form is a single-page JS flow. There's no page load between steps, so **GTM cannot
  > see step transitions on its own.** The front-end dev has to push to the dataLayer at each step —
  > here's the actual JSON — and GTM only *listens* via Custom Event triggers."
- Show the **step-view vs step-complete** decision: "I track both entry and exit per step, so I can
  see people who *reach* the confirm screen but don't confirm — that gap is invisible if you only
  track completions."
- Close with **Google Ads**: "I import `booking_confirmed` as the primary conversion — it's the
  actual booked appointment, closest to revenue. I noted the volume caveat and keep Call/WhatsApp
  as secondary signals so Smart Bidding still has data to learn from."

## 2:20–5:20 — Task 2: Landing Page — LIVE demo (this is the make-or-break section)
- Show the page on mobile viewport: "Single self-contained HTML file, no frameworks, no network
  requests. Copy speaks to a working professional in Bengaluru with knee or back pain — not generic
  filler. Two fields only, trust stats up top, one CTA above the fold."
- **Open DevTools → Console. Type `dataLayer` → show it's `[]`.**
  > "Empty on load — the push does **not** fire on page load."
- Fill Name + phone, **click submit**.
- **Type `dataLayer` again → show the object.**
  > "There it is — `consultation_form_submitted` with five parameters, fired on submit. And the form
  > flipped to the thank-you state with no page reload — the URL didn't change."
- Quick credibility beat: enter a bad phone → show the inline error and that **nothing** gets pushed.
  > "It's genuinely wired — invalid input is blocked and never fires a conversion."
- Mention: "Engineered for 90+ mobile PageSpeed — text hero, system fonts, inline SVG, zero images,
  CLS near zero. Screenshot's in the repo."

## 5:20–8:00 — Task 3: Integration Design (show the markdown)
- Architecture in one breath: "Form → a thin serverless function, a Cloudflare Worker → HubSpot
  upsert → Karix WhatsApp template → Google Ads conversion. I chose a direct serverless function
  over Zapier/Make because I need control over dedupe, retry ordering, and the 2-minute SLA — the
  low-code tools add latency and hide error handling."
- **The HubSpot trap — say this explicitly:**
  > "The catch: HubSpot deduplicates on **email by default**, and we collect no email here. A naive
  > create would make a new duplicate contact on every submit. So I create a **unique custom phone
  > property** and upsert with `idProperty` on it, after normalizing to E.164 — same phone updates
  > the existing record instead of duplicating."
- Failure point + SLA: "Biggest risk is the synchronous chain to third-party APIs. I queue the
  payload with a stable submission ID, return success to the patient immediately, retry with a
  dead-letter fallback. For the WhatsApp 2-min SLA I timestamp each stage, alert on the Karix
  delivery webhook, and run a synthetic canary so a silent outage surfaces before real patients do."
- Close: "Repo's linked below — happy to go deeper on any of it. Thanks."

---

## Likely follow-up questions — be ready (they said they'll ask)

**Q: "Who writes the dataLayer push for the booking form — you or the front-end dev?"**
> The front-end dev writes it. GTM cannot observe multi-step form state — no page load, no URL
> change. The dev emits `window.dataLayer.push()` at each validated step transition; GTM listens via
> Custom Event triggers. I'd hand them the exact event names, params, types, and fire-timing (it's
> spelled out in Task 1, including the Step 2 brief and edge cases like back-navigation and failed
> validation).

**Q: "Show me the form submit firing in the console."**
> (Do it live — see the demo section. `dataLayer` empty on load → submit → push appears.)

**Q: "If two patients submit with the same phone number but different names, what happens?"**
> Phone is my identity key, so the existing HubSpot record updates rather than duplicating. But
> because the name changed, I raise a **manual-review flag** — a shared phone (household/clinic
> front desk) shouldn't silently overwrite the name or the WhatsApp greeting would go to the wrong
> person and the booking could attach to the wrong patient. Staff disambiguate before the consult.

**Q: "Why `booking_confirmed` for Google Ads and not the form submit / calls?"**
> It's the macro-conversion closest to revenue — an actual booked appointment. Optimizing to clicks
> or form-opens teaches Smart Bidding to chase cheap intent. I flagged the volume trade-off and keep
> Call/WhatsApp as secondary actions to enrich the signal while booking volume is still thin.
