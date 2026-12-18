# Site architecture plan — Emmanuel Kasuba

Silver/black, Oswald, full-width sections, text-only heroes. Favicons from `IMG_.jpg` in `assets/`.

---

## Global (every page)

| Element | Purpose |
|--------|---------|
| **Header** | Logo → `index.html`. Nav: About (`#identity`), Work (`#work`), Thoughts, Testimonials, Contact (`#contact`), ZUT A+, SHD AI (intelligent-health.vercel.app), Volante'. Mobile drawer. |
| **Favicon** | `favicon.ico`, `assets/favicon-*.png`, `apple-touch-icon.png`. |
| **Footer** | Injected via `site.js`: brand, home anchors, Thoughts, Testimonials, projects, connect. |
| **Scripts** | `site.js`, `script.js`. |

---

## `index.html` — Home (all-in-one)

| # | Section | Anchor | Content |
|---|---------|--------|---------|
| 1 | **Hero** | — | Tagline, name, lead, availability; links to #work, email, About, Thoughts; quick facts (`.hero-facts`: based in, builds with, focus, status) |
| 2 | **Statement band** | — | *Secure tech that actually serves people.* |
| 3 | **Selected work** | `#work` | Live projects only: Jonda Bus Tours, Noted, St Peter's Anglican Church app. Then **Roles**: SHDAI (intelligent-health.vercel.app), Volante Labs, ZUT A+ Club |
| 4 | **Expertise band** | — | Cybersecurity, web security, React; stack groups (languages, frontend & mobile, backend & data, tools) |
| 5 | **Identity** | `#identity` | Spiritual compass, technical prowess |
| 6 | **Journey** | `#journey` | Short-term / long-term vision |
| 7 | **Learning band** | — | Degree and year status only (course list removed until results are out); earlier coursework line |
| 8 | **Testimonials preview** | — | 3 quotes → detail pages |
| 9 | **Values band** | — | Faith · Security · Craft · Community |
| 10 | **Contact** | `#contact` | Email first, then phone, location, availability, GitHub, LinkedIn |
| 11 | **Footer** | — | Shared |

---

## `my-essays.html` — Thoughts

Index (`.content-index`) → `essay-*.html` reading pages with back bar.

---

## `testimonials.html` — Testimonials

Index → `testimonial-*.html` reading pages.

---

## Redirects

| Old file | Target |
|----------|--------|
| `identity.html` | `index.html#identity` |
| `journey.html` | `index.html#journey` |
| `contact.html` | `index.html#contact` |

---

## File tree

```
ME/
├── index.html
├── my-essays.html
├── testimonials.html
├── essay-*.html
├── testimonial-*.html
├── identity.html          (redirect)
├── journey.html           (redirect)
├── contact.html           (redirect)
├── styles.css
├── script.js
├── site.js
└── assets/
```
