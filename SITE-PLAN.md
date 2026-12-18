# Site architecture plan — Emmanuel Kasuba

Silver/black, Oswald, full-width sections, text-only heroes. Favicons from `IMG_.jpg` in `assets/`.

---

## Global (every page)

| Element | Purpose |
|--------|---------|
| **Header** | Logo → `index.html`. Nav: About (`#identity`), Work (`#work`), Thoughts, Testimonials, Contact (`#contact`), ZUT A+, SHD AI, Volante'. Mobile drawer. |
| **Favicon** | `favicon.ico`, `assets/favicon-*.png`, `apple-touch-icon.png`. |
| **Footer** | Injected via `site.js`: brand, home anchors, Thoughts, Testimonials, projects, connect. |
| **Scripts** | `site.js`, `script.js`. |

---

## `index.html` — Home (all-in-one)

| # | Section | Anchor | Content |
|---|---------|--------|---------|
| 1 | **Hero** | — | Large left name, ZUT A+ lead, links to #identity, #journey, Thoughts, #contact |
| 2 | **Statement band** | — | *Secure tech that actually serves people.* |
| 3 | **Identity** | `#identity` | Spiritual compass, technical prowess |
| 4 | **Expertise band** | — | Cybersecurity, web security, React, threat hunting |
| 5 | **Tech stack** | — | C++, Python, SQL, JS, React, etc. |
| 6 | **Journey** | `#journey` | Short-term / long-term vision |
| 7 | **Learning band** | — | ZUT BSEC Year 2 Sem 2: BIT 1111, BIT 1120, ICT 1100, BIT 1160, BIT 2261 (pending); ZUT A+ link |
| 8 | **Milestones** | — | MVPs, pilots, funding, core team |
| 9 | **Values band** | — | Faith · Security · Craft · Community |
| 10 | **Ventures** | — | ZUT A+ Club, Smart Health Digital AI, Volante Labs, Noted (live links only, with Emmanuel's role) |
| 11 | **Selected work** | `#work` | Jonda Bus Tours, church apps, Tauka Safaris, Madnachi Ops Hub (private code, no links) |
| 12 | **Testimonials preview** | — | 3 quotes → detail pages |
| 13 | **Contact** | `#contact` | Email, phone, location, availability, GitHub, LinkedIn |
| 14 | **Collaboration band** | — | Email CTA |
| 15 | **Footer** | — | Shared |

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
