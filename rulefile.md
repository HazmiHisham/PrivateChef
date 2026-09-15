# RANTAU Private Dining — Project Rules

> **Brand:** Rantau by Chef Haziq  
> **Live site:** https://rantauprivatedining.com/  
> **App folder:** `PRIVATE CHEF/`  
> **Type:** Single-page marketing & booking website (no backend, no router)

Use this file as the source of truth when editing, extending, or debugging this project.

---

## 1. Tech stack

| Layer | Choice | Version (approx.) |
|-------|--------|-------------------|
| Framework | React | 19.x |
| Build tool | Vite | 8.x |
| Language | JavaScript (JSX) | ES modules (`"type": "module"`) |
| Styling | Tailwind CSS | v4 via `@tailwindcss/vite` |
| Animation | Framer Motion | 12.x |
| Linting | ESLint flat config | `eslint.config.js` |

**Not used:** TypeScript, React Router, Redux/Zustand, backend API, CMS, test runner.

---

## 2. Commands

Run from `PRIVATE CHEF/`:

```bash
npm run dev      # local dev server
npm run build    # production build → dist/
npm run preview  # preview production build
npm run lint     # ESLint
```

---

## 3. Project structure

```
PRIVATE CHEF FILE/
├── rulefile.md                 ← this file
└── PRIVATE CHEF/
    ├── index.html              ← meta, favicon, canonical URL
    ├── vite.config.js          ← React + Tailwind plugins
    ├── eslint.config.js
    ├── package.json
    ├── public/                 ← static files served as-is
    │   ├── favicon.png
    │   ├── logo-rantau.png
    │   ├── menu.png
    │   ├── videos/             ← compressed MP4 gallery videos
    │   └── song/               ← background music (.m4a)
    └── src/
        ├── main.jsx            ← React entry (StrictMode)
        ├── index.css           ← Tailwind import + brand tokens + utilities
        ├── App.jsx             ← main app (~1600 lines, most logic & UI)
        ├── App.css             ← legacy/unused styles (prefer Tailwind)
        ├── components/
        │   └── BrandBackground.jsx
        └── assets/             ← imported images (Vite-processed)
            ├── logo-rantau.png
            ├── bg-batik-5.PNG
            ├── haziq.PNG
            ├── dessert-*.PNG
            └── menucard1.png
```

---

## 4. Architecture & patterns

### Single-page app

- One scrollable page with anchor sections: `#hero`, `#about`, `#services`, `#testimonials`, `#gallery`, `#faq`, `#contact`.
- **No React Router.** Navigation uses `<a href="#section-id">`.
- Most UI lives in **`src/App.jsx`** as co-located constants + subcomponents (`HeroSection`, `Section`, `ReservationForm`, `VideoCarousel`, etc.).

### When to split files

- Extract a new component only when it is reused or clearly large enough to improve readability.
- Keep **content/copy constants** near the top of `App.jsx` unless splitting into a dedicated data file is explicitly requested.
- `BrandBackground` is the only shared layout component today.

### React conventions

- Functional components only.
- Hooks: `useState`, `useEffect`, `useRef`.
- No class components.
- Prefer named function components for sections/helpers inside `App.jsx`.

---

## 5. Internationalization (i18n)

**Languages:** English (`en`) and Bahasa Malaysia (`ms`).

### Patterns

```js
// Helper
function pick(copy, lang) {
  return copy[lang] ?? copy.en
}

// Inline bilingual objects
const navItems = [
  { id: 'about', en: 'About', ms: 'Tentang' },
]

// Large UI strings
const uiCopy = { en: { ... }, ms: { ... } }
const t = uiCopy[lang]
```

### Rules

- **Every user-visible string** must exist in both `en` and `ms`.
- Use `pick(item, lang)` or `item[lang]` for list data; use `t.key` for `uiCopy`.
- Language state: `const [lang, setLang] = useState('en')` in `App`.
- `LanguageToggle` component switches `en` / `ms`.
- Do **not** add a third language without updating all copy objects.

---

## 6. Brand & design system

### Colors (CSS variables in `index.css`)

| Token | Hex | Usage |
|-------|-----|--------|
| `--rantau-gold` | `#c4a35a` | Primary accent, CTAs, borders |
| `--rantau-gold-light` | `#e8d4a8` | Headings, hover text |
| `--rantau-gold-dark` | `#9a7b3c` | Darker gold accents |
| `--rantau-charcoal` | `#121110` | Page background |
| `--rantau-charcoal-light` | `#1c1917` | Cards, panels |

### Tailwind brand utilities

- `text-rantau-gold`, `bg-rantau-gold`, `border-rantau-gold`
- `hover:text-rantau-gold`, `hover:bg-rantau-gold`

### Typography

- **Body:** Inter (Google Fonts)
- **Brand/headings:** Cormorant Garamond — class `font-brand`

### Visual style

- Dark luxury theme: charcoal background + gold accents.
- Full-page **batik background** via `BrandBackground` + overlay gradient.
- Cards: `border-[#c4a35a]/20`, `bg-[#1a1816]/70`, subtle gold rings/shadows.
- Section headings: gold kicker + cream `#f5eed8` title.

### Logo

- File: `src/assets/logo-rantau.png` (import) and `public/logo-rantau.png`.
- Official URL constant: `RANTAU_SITE_URL = 'https://rantauprivatedining.com/'`.
- Logo in header, hero, and footer links to live site.
- Use `object-contain` for logo — **never crop** the full lockup.

---

## 7. Key features & behavior

### Hero

- Rotating background slides (`heroSlideImages`), interval `SLIDE_INTERVAL_MS = 5000`.
- Framer Motion fade/scale on slides.
- Logo + bilingual headline + CTA buttons (`#gallery`, `#contact`).

### Gallery

- **Photos:** imported from `src/assets/` (`galleryImages`).
- **Videos:** served from `public/videos/` (`clientVideos`).
- Videos are **always muted**; volume controls hidden via `.video-no-volume` in CSS.
- Video carousel: swipe/arrows, click to play inline.

### Booking / contact

- `ReservationForm` collects: name, destination, menu, pax, date, theme.
- Menu dropdown: `RANTAU Signature Menu` | `Custom menu`.
- Submit opens **WhatsApp** with pre-filled message (`buildWhatsAppUrl`).
- WhatsApp number: `60172046561` (`WHATSAPP_NUMBER`).

### Other UX

- Sticky header + mobile hamburger nav.
- Background music toggle (`/song/Instrumental Music.m4a`).
- Scroll-to-top button.
- Section scroll-reveal animations (Framer Motion `whileInView`).
- Floating WhatsApp CTA (bottom-right).

### Removed / do not re-add without request

- Standalone **Menu section** was removed; menu content lives in gallery experience cards + hero slide `/menu.png`.

---

## 8. Assets

| Type | Location | Notes |
|------|----------|--------|
| Logo, chef photo, desserts | `src/assets/` | Import in JSX for Vite hashing |
| Videos, music, favicon | `public/` | Reference with absolute path `/videos/...` |
| Hero external images | Unsplash URLs | In `heroSlideImages` array |
| Large PNGs | Prefer compression before commit |

When adding images:

- **Gallery photos:** import from `src/assets/`.
- **Videos/audio:** place in `public/` and reference as `/path/file.ext`.

---

## 9. Animation (Framer Motion)

Shared variants at top of `App.jsx`:

```js
const sectionReveal = { hidden: { opacity: 0 }, show: { ... } }
const sectionItem = { hidden: { opacity: 0, y: 40 }, show: { ... } }
```

- Wrap sections with `<motion.section variants={sectionReveal} whileInView="show" viewport={{ once: false, amount: 0.15 }}>`.
- Keep animations subtle and on-brand — no bouncy/playful motion.

---

## 10. Accessibility & SEO

- `index.html`: title, description, viewport, canonical URL, favicon.
- Meaningful `alt` text on images (bilingual where applicable).
- `aria-label` on icon-only buttons (menu, music, scroll-top, carousel).
- External links: `target="_blank"` + `rel="noreferrer"`.
- Form required fields marked with gold asterisk.

---

## 11. Social & external links

| Platform | URL |
|----------|-----|
| Website | https://rantauprivatedining.com/ |
| Instagram | https://www.instagram.com/rantau.privatedining |
| TikTok | https://www.tiktok.com/@rantau.bychefhaziq |
| WhatsApp | `https://wa.me/60172046561` |

Keep handles consistent with `@rantau.privatedining` / `@rantau.bychefhaziq`.

---

## 12. Coding rules for AI & contributors

### Do

- Match existing Tailwind + gold/charcoal palette.
- Add **both EN and BM** copy for any new text.
- Keep changes **focused** — this is a marketing SPA, not a large app framework.
- Use existing helpers: `pick()`, `buildWhatsAppUrl()`, `Section`, `uiCopy`.
- Test with `npm run build` after non-trivial changes.
- Preserve video mute behavior and background music toggle.

### Don't

- Don't introduce TypeScript, routing libraries, or a backend unless explicitly asked.
- Don't use pure white-on-black high contrast — stay on brand (gold + charcoal + cream).
- Don't commit secrets or `.env` credentials (project has none today).
- Don't force-push or amend commits unless the user requests it.
- Don't create commits unless the user asks.
- Don't re-add a separate Menu section without confirmation.
- Don't enable video volume controls — videos stay muted by design.

### Styling preference

- Prefer Tailwind utility classes inline.
- Use CSS variables from `:root` for brand colors.
- `@import "tailwindcss"` in `index.css` (Tailwind v4) — no separate `tailwind.config.js`.

---

## 13. Content reference (quick map)

| Content | Location in `App.jsx` |
|---------|------------------------|
| Nav labels | `navItems` |
| Hero copy | `heroCopy`, `heroSlideImages` |
| UI strings | `uiCopy.en` / `uiCopy.ms` |
| Services/differentiators | `rantauDifferentiators` |
| Experience timeline | `experienceTimeline` |
| Booking steps | `bookingProcess` |
| Terms | `termsContent` |
| Reservation policy | `reservationPolicies` |
| Gallery | `galleryImages`, `clientVideos` |
| Testimonials | `testimonials` |
| FAQ | `faqs` |
| Form options | `menuOptions`, `themeOptions` |

---

## 14. Deployment notes

- Build output: `PRIVATE CHEF/dist/`.
- Canonical domain: **rantauprivatedining.com**.
- Ensure `public/videos/` and `public/song/` are deployed with the build.
- Vite bundles imported assets from `src/assets/` automatically.

---

*Last updated to reflect: React 19 + Vite 8 + Tailwind v4 + Framer Motion, bilingual EN/BM SPA, WhatsApp booking flow, RANTAU brand assets.*
