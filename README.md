# OrthoNow × Namoza — Developer Assignment (Position 1: Client Web + Martech)

Submission for the Namoza Developer assignment. Three deliverables for the **OrthoNow** account
(9 orthopaedic clinics across Bengaluru, Hyderabad & Chennai), built as real, working output.

> **Candidate:** Sugandh Sharma · **Submitted to:** himanshu@namoza.com / naman@namoza.com

> 🔗 **Live landing page (Task 2):** https://sugandhsharma.github.io/orthonow-namoza-assignment/task-02-landing-page/

---

## What's in this repo

| Task | Deliverable | File |
|---|---|---|
| **01 — GTM Event Schema** | Full event schema (table), 3-step booking funnel with real dataLayer JSON, GA4 Funnel Exploration setup, Google Ads conversion choice | [`task-01-gtm-event-schema.md`](task-01-gtm-event-schema.md) |
| **02 — Landing Page** | Single self-contained `index.html` (HTML + CSS + vanilla JS, zero frameworks, zero network requests) + verified dataLayer push + PageSpeed evidence | [`task-02-landing-page/`](task-02-landing-page/) |
| **03 — Integration Design** | 300–400 word end-to-end HubSpot ↔ Karix WhatsApp ↔ Google Ads architecture | [`task-03-integration-design.md`](task-03-integration-design.md) |

```
namoza-orthonow-assignment/
├── README.md                        ← you are here
├── task-01-gtm-event-schema.md      ← Task 1
├── task-02-landing-page/
│   ├── index.html                   ← Task 2 deliverable (single self-contained file)
│   └── PAGESPEED.md                 ← how the 90+ mobile score is achieved + screenshot
├── task-03-integration-design.md    ← Task 3
├── LOOM-SCRIPT.md                   ← 8-minute walkthrough script
├── index.html                       ← GitHub Pages redirect only → task-02-landing-page/ (NOT a deliverable)
└── .nojekyll                        ← serves files as-is on GitHub Pages
```

---

## Task 02 — how to run & verify (30 seconds)

The page is a **single file with no dependencies**. Two ways to see it:

1. **Fastest:** double-click `task-02-landing-page/index.html` — it runs from `file://`, no server needed.
2. **For DevTools / PageSpeed:** serve it over HTTP, e.g.
   ```bash
   cd task-02-landing-page
   python -m http.server 8137
   # open http://127.0.0.1:8137/index.html
   ```

**To see the GTM dataLayer push fire (this is the important bit):**

1. Open the page, then open **DevTools → Console**.
2. Type `dataLayer` and press Enter → it's an **empty array `[]`** (the push does **not** fire on page load).
3. Fill **Name** + a valid **10-digit mobile** → click **Get my expert opinion**.
4. Type `dataLayer` again → you'll see the push:

```js
[{
  event: 'consultation_form_submitted',
  form_location: 'consultation_landing_page',
  lead_source: 'paid_campaign',
  city: 'Bengaluru',
  clinic_preference: 'bengaluru_network',
  specialty_interest: 'knee_back_pain'
}]
```

The form then swaps to a thank-you state **without a page reload**.

### Verified in a real browser

| Check | Result |
|---|---|
| Runs with **zero external network requests** (system fonts, inline SVG, inline CSS/JS, inline favicon) | ✅ |
| `dataLayer` is empty on page load — push fires **only on submit** | ✅ |
| Submit fires `consultation_form_submitted` with **5 parameters** (≥2 required) | ✅ |
| Thank-you state shows **without page reload** (URL unchanged) | ✅ |
| Invalid phone → **no push**, accessible inline error (`aria-invalid`) — the form is genuinely wired | ✅ |
| Indian mobile validation incl. `+91` / spaced-autofill normalization (`+91 98765 43210` → `9876543210`) | ✅ |
| Console is clean (0 errors/warnings) | ✅ |

### PageSpeed

The page is engineered for a **90+ mobile** score (see [`task-02-landing-page/PAGESPEED.md`](task-02-landing-page/PAGESPEED.md)):
text-only LCP hero, no web fonts, no raster images, no render-blocking resources, explicit
dimensions on all SVGs to keep **CLS ≈ 0**, and ~5 KB of deferred vanilla JS. The final
`pagespeed-mobile.png` screenshot is captured after deploying the page to a public URL
(GitHub Pages) — instructions in `PAGESPEED.md`.

---

## Key design decisions (the "why", not just the "what")

- **Task 1 — GTM listens, it does not generate.** The 3-step booking form is a JS-driven single-page
  flow: no page loads, no URL changes between steps. GTM has **no native way** to observe which step
  a user is on, so the **front-end developer** must emit `window.dataLayer.push()` at each step
  transition and GTM consumes them via **Custom Event triggers**. Task 1 includes the exact dev brief
  for implementing Step 2, plus entry (`booking_step_view`) *and* exit (`booking_step_complete`)
  events so the "reached confirm but didn't confirm" gap is measurable.
- **Task 2 — the form is real, and proven live.** No fake wiring: submit is `preventDefault`-ed,
  validated, pushes to `dataLayer`, and toggles the DOM. Verified in-browser (evidence above).
- **Task 3 — HubSpot dedupes on email, not phone.** This flow collects **no email**, so a naive
  create makes a duplicate on every resubmit. The answer uses a **unique custom phone property +
  `idProperty` upsert** (with E.164 normalization and a search-then-patch race fallback), and
  handles the two-names-one-phone case explicitly.

---

## Submission checklist

- [x] Task 1 — schema as markdown table + real dataLayer JSON snippets
- [x] Task 2 — single self-contained HTML file, live-verified dataLayer push
- [ ] Task 2 — **PageSpeed mobile 90+ screenshot** (deploy to GitHub Pages, run PageSpeed, save `pagespeed-mobile.png`)
- [x] Task 3 — written answer (394 words, within 300–400)
- [ ] **Loom** (max 8 min) — script in `LOOM-SCRIPT.md`
- [ ] Email repo + Loom links to **naman@namoza.com**, subject: `Developer Assignment - Sugandh Sharma`, cc access to **himanshu@namoza.com**
