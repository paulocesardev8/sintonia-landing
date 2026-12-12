# Sintonia Solutions — High-Performance Landing Page & Conversion Tracking

The website of my growth and paid-traffic business, built from scratch with **zero frameworks**: one hand-crafted HTML page with lazily loaded 3D scenes, two serverless functions for lead capture and **server-side conversion tracking**, deployed on Vercel.

🔗 **Live:** [sintoniasolutions.com.br](https://sintoniasolutions.com.br)

> The site content is in Portuguese (it serves the Brazilian market). The code, architecture and this case study are what this repository showcases.

---

## The problem

A service business needs a page that **loads fast on mobile**, **looks premium**, and, most importantly, **tells the ad platforms exactly which visitors became leads and customers**. Browser-only pixels lose a large share of events (ad blockers, iOS privacy, closed tabs), which makes campaign optimization guesswork.

## The solution

- A lightweight, framework-free front end tuned for Core Web Vitals.
- A lead-qualification flow that sends structured leads to a CRM board and hands the visitor off to WhatsApp with full context.
- **Server-side purchase tracking**: the payment provider's webhook triggers a Meta Conversions API event, so every sale is attributed even when the browser pixel fails.

## Architecture

```
                         ┌──────────────────────────┐
 Visitor ──► index.html ─┤ Meta Pixel (browser)     │──► Meta Ads
   │                     └──────────────────────────┘
   │  qualification form
   ▼
 /api/lead  (Vercel Function)
   ├─► Trello API: creates a card in the "new lead" list (with UTMs, fbclid, gclid)
   └─► returns a pre-filled WhatsApp URL with the lead's context

 Payment approved (InfinitePay)
   ▼
 /api/infinitepay-webhook  (Vercel Function)
   ├─► SHA-256 hashing of customer PII (email, phone, name) for Advanced Matching
   └─► Meta Conversions API: server-side "Purchase" event (value in BRL)
```

## Highlights

### Performance
- Hero video reduced by **~90% (16 MB → 1.6 MB)**, with a poster image and immutable caching.
- Critical images served as **WebP**, with the **LCP element preloaded**.
- **Non-blocking font loading** and inline CSS (one round-trip for first paint).
- **Three.js loaded on demand** through dynamic `import()` and an import map, so 3D scenes never block the first render.
- Long-lived `Cache-Control: immutable` headers for media, images and fonts (`vercel.json`).

### Tracking & growth engineering
- Meta Pixel with custom events plus **Advanced Matching** on the Lead event, raising Meta's **Event Match Quality from ~6 to ~9**.
- **Server-side Purchase events** through the Meta Conversions API, triggered by the payment webhook.
- UTM, `fbclid` and `gclid` captured with each lead for attribution.

### Front end & UX
- Scroll-driven scenes, a 3D laptop, and smooth scrolling (Lenis) built with vanilla JavaScript, `IntersectionObserver` and `requestAnimationFrame`.
- Lead qualification modal shown before the WhatsApp hand-off.
- Launch pop-up with a countdown by pricing tier and a thank-you page.

### Accessibility
- Semantic HTML, skip link, `aria-label` on icon controls and visible keyboard focus.
- WCAG AA contrast and a clear heading hierarchy.
- Respects `prefers-reduced-motion` (turns off marquees, reveals and smooth scroll).
- Touch targets of at least 44 px.

## Tech stack

HTML5 · CSS (custom properties, mobile-first) · vanilla JavaScript · Three.js · Lenis · Node.js serverless functions · Vercel · Meta Pixel & Conversions API · Trello API · InfinitePay webhooks

## Project structure

```
.
├── index.html               # main landing page (HTML + CSS + JS inline)
├── classico.html            # previous version of the landing page (/classico)
├── novo.html                # portfolio / cases page (/novo)
├── contractors.html         # landing page for Brazilian contractors in the US
├── house-cleaning.html      # landing page for Brazilian house-cleaning businesses in the US
├── obrigado.html            # thank-you page after purchase
├── api/
│   ├── lead.js              # lead form → Trello card + WhatsApp hand-off
│   └── infinitepay-webhook.js  # payment webhook → Meta Conversions API
├── vercel.json              # rewrites, clean URLs and cache headers
└── *.webp, *.png, *.mp4     # images, hero video and poster
```

## Running locally

It is a static site, so any local server works:

```bash
npx vercel dev          # runs the page and the /api functions
# or, page only:
npx http-server -p 5500
```

### Environment variables (Vercel)

| Variable | Used by | Purpose |
|---|---|---|
| `TRELLO_API_KEY`, `TRELLO_TOKEN`, `TRELLO_LIST_ID` | `api/lead.js` | Create lead cards in Trello |
| `META_PIXEL_ID` | `api/infinitepay-webhook.js` | Pixel that receives server events |
| `META_CAPI_ACCESS_TOKEN` | `api/infinitepay-webhook.js` | Conversions API access token |

Without the Meta token, the webhook still returns `200` and simply skips the server-side event.

---

**Paulo Cesar**, Front-end Developer & Growth Engineer · [LinkedIn](https://www.linkedin.com/in/paulo-cesar-techmkt/) · [GitHub](https://github.com/paulocesardev8)
