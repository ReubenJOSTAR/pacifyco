# Pacify — project notes for Claude

Marketing/waitlist site for **Pacify**, a babysitter-matching service in Bangalore. Pure static HTML/CSS/JS — no build step, no `package.json`, no `node_modules`. Deployed on Vercel from GitHub (`main`); `vercel.json` sets `cleanUrls`, so pages are linked without `.html` (`/sitters`, `/blog`, `/amommymus`, `/privacy`). Those links don't resolve when opening files directly via `file://`.

## Layout

Everything lives inside the oddly-named folder (keep the name as-is, don't rename it):

```
"Pacify — Babysitter service in Bangalore (1)/"
  index.html     — home page (React-templated, see below)
  blog.html      — plain static HTML page, linked from nav
  blog.css       — shared styles for blog.html and blog/*.html
  blog/<slug>.html — one static page per blog post (banner image + body); served at /blog/<slug>
  privacy.html   — privacy policy, linked from every footer
  sitters.html   — static landing page for recruiting babysitters, with its own EmailJS sitter form
  amommymus.html — "A'mommy'mous": static page where parents write anonymous letters, emailed via EmailJS
  support.js     — GENERATED runtime, do not hand-edit (see below)
  vendor/        — vendored react.js + react-dom.js (loaded via <script src>, no npm)
  vercel.json    — Vercel config (cleanUrls, no trailing slash)
  assets/        — images (hashed filenames from the original export + a couple of human-named PNGs added later)
LICENSE          — MIT, copyright ReubenJOSTAR
```

## index.html is special — read before editing

`index.html` is output from an AI site-builder's "dc-runtime" (the comment at the top of `support.js` says *"GENERATED from dc-runtime/src/*.ts — do not edit. Rebuild with `bun build.ts`"*). That source repo isn't present here, so:

- **Never hand-edit `support.js`.** It's the compiled runtime that turns the `<x-dc>...</x-dc>` block into a React app (templating, `{{ expr }}` interpolation, event binding, scroll-reveal animations, etc.).
- The actual page content/markup lives inside `<x-dc> ... </x-dc>` in `index.html`, written as HTML with Handlebars-style `{{ }}` interpolation (e.g. `onClick="{{ setParent }}"`).
- The page's **logic** (state, handlers, EmailJS submit, scroll/reveal wiring) lives in the `<script type="text/x-dc" data-dc-script>` block near the end of `index.html`, as a `class Component extends DCLogic { ... }`.
- Editing plain text/copy/markup inside `<x-dc>` is safe. Adding new interactive behavior means adding methods to that `Component` class and wiring them with `{{ methodName }}`.
- The home page has a dismissible "New: A'mommy'mous" banner at the top (`.promo`, inside `<sc-if value="{{ promo }}">`). Its state is `promo`/`closePromo` in `renderVals()`, and dismissal is remembered in `localStorage` key `pf-promo-amommymus`. To announce something else, change the copy/link and rename that key so returning visitors see it again.
- Conditionals in the template use `<sc-if value="{{ flag }}" hint-placeholder-val="{{ false }}">`.
- `blog.html`, `sitters.html`, `amommymus.html`, `privacy.html` and the blog posts are **not** part of this runtime — they're independent static HTML pages with their own inline `<style>`, no React, no `<x-dc>`. Edit them directly like normal HTML.

## Navigation / linking

- `sitters.html` is fully wired: home page nav, mobile menu, footer and the hero "Register as a Sitter" button all link to `/sitters` (there is no sitter-mode waitlist any more).
- Every page's footer links to About, Services, Pricing, FAQ, Sitters, Blog, A'mommy'mous, Register as a Parent and Privacy. The footer markup is duplicated per page, so **a new page/link must be added to each footer by hand** (`index.html`, `blog.html`, `privacy.html`, `sitters.html`, `amommymus.html`, every `blog/*.html`).
- Every navbar (desktop links on all pages, plus `index.html`'s mobile menu) ends with an "A'mommy'mous" link styled inline in orange (`color: #E5533E; font-weight: 600`) to make it stand out. Navbars are duplicated per page too.
- `amommymus.html` has its own copy of the navbar/footer with namespaced classes (`.pfn-*`, `.pff-*`) because the page already uses `.foot` and `.copy`; it also has fixed colours so it matches the other pages when the page itself is in dark mode.
- Untracked drafts in the site folder (`*.docx` blog drafts, `pricing.jpeg`) are intentionally left uncommitted.

## Business facts (for copy/content changes)

- Pricing: three plans, picked per booking, paid by the hour (no packs, no minimum hours):
  - **Pause ₹499/hr** — verified sitter, video call before first booking, one child only.
  - **Unwind ₹699/hr** — adds picking your sitter from profiles and out-and-about sitting; extra child at an extra charge.
  - **Recharge ₹899/hr** — adds help with bath time; extra children free.
- Policies: children aged 1.5+ (18 months), cancel at least 3 hours ahead, sitters verified by 7 checks (govt ID, university/work ID, reference, police, psychologist screening, health self-declaration, signed terms).
- Contact: phone `+91 88488 73841`, email shown on the site `query@pacifyco.in` (EmailJS still notifies `query.pacifyco@gmail.com`).
- Forms submit via **EmailJS** (one account, service `service_4ghi7v6`, notify email `query.pacifyco@gmail.com`), configured inline in each page's script:
  - Parent waitlist (`index.html`) and sitter application (`sitters.html`): template `template_hx12jan`.
  - A'mommy'mous letters (`amommymus.html`): template `template_k3fyn45`, variables `{{message}}`, `{{mood}}`, `{{signoff}}`, `{{sent_at}}`, `{{to_email}}`.
  - The EmailJS public key is embedded in the pages; this is normal for EmailJS's client-side SDK (it's designed to be public), not a leaked secret. All forms share the account's monthly send quota.

## Blog posts

- Each post is its own page in `blog/` (copy an existing one). Its card is an entry in the `POSTS` array in `blog.html` (`slug` must match the filename; `card` = card image, banner lives in the post page).
- Post pages use absolute paths (`/assets/...`, `/blog.css`) because they live in a subfolder.

## Working conventions

- No linter/build/test tooling exists — changes are verified by opening the HTML file directly in a browser. To sanity-check an inline script, extract it and run `node --check`.
- Git: single `main` branch, MIT licensed. No `.gitignore` present yet — watch for OS cruft (e.g. `Thumbs.db`) before committing.
