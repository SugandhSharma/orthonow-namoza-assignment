# PageSpeed / Core Web Vitals — Task 02

**Requirement:** 90+ on PageSpeed Insights **Mobile**.

PageSpeed Insights (Lighthouse) needs a **public URL** — it cannot test a `file://` path or
`localhost`. So the score is captured after deploying this single file to a public host.

## How to get the screenshot (5 minutes)

1. **Deploy** — the simplest route is GitHub Pages:
   - Push this repo to GitHub.
   - Settings → Pages → Source: `main` branch, `/root` (or point it at `task-02-landing-page/`).
   - The page goes live at `https://<user>.github.io/<repo>/task-02-landing-page/`.
   - (Netlify Drop — https://app.netlify.com/drop — works too: drag the `task-02-landing-page` folder in.)
2. **Test** — open https://pagespeed.web.dev/, paste the live URL, select the **Mobile** tab, Analyze.
3. **Screenshot** — save the Performance ring + Core Web Vitals as **`pagespeed-mobile.png`** in this folder.

## Why this page scores 90+ (the engineering behind it)

Lighthouse Mobile penalizes network weight, render-blocking, and layout shift. This page removes all three:

| Lighthouse factor | How it's handled |
|---|---|
| **LCP (Largest Contentful Paint)** | Hero is **plain text** on a CSS gradient — no image to download or decode. LCP element paints on first frame. |
| **Zero render-blocking requests** | No external CSS, no web fonts, no CDN scripts. All CSS is inline in one `<style>`; the only JS is a tiny inline IIFE at the end of `<body>`. |
| **Network payload** | **No external requests at all** — system font stack, inline SVG icons/logo, inline empty favicon (`<link rel="icon" href="data:,">`). Single file ≈ 20 KB, no round-trips. |
| **CLS (Cumulative Layout Shift)** | Every SVG has explicit `width`/`height`; the inline validation-error slots reserve `min-height` so showing an error doesn't shift layout. CLS ≈ 0. |
| **TBT (Total Blocking Time)** | ~5 KB of vanilla JS, runs after parse, no long tasks, no framework hydration. |
| **Accessibility / Best Practices / SEO** | Semantic landmarks, `<label>`-bound inputs, `aria-live` thank-you, `aria-invalid` errors, `<meta viewport>`, `lang="en"`, descriptive `<title>` + meta description, sufficient colour contrast. |

## Local Lighthouse (optional, if you want a number before deploying)

```bash
cd task-02-landing-page
python -m http.server 8137 &
npx lighthouse http://127.0.0.1:8137/index.html \
  --preset=desktop --form-factor=mobile --screenEmulation.mobile \
  --only-categories=performance,accessibility,best-practices,seo \
  --view
```

> Note: a local run can differ from the public PageSpeed score (throttling/network differ). The
> **public PageSpeed Insights Mobile screenshot** is the one to submit.
