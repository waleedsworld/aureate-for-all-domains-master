# Acceptly AI — Landing Page 🎓✨

> _Applying to college shouldn't feel like a part-time job. Acceptly AI wants to make it a one-click affair._

This is the **beta launch / early-access landing page** for **Acceptly AI**, an AI-powered college
counseling concept: apply to colleges with one click, chat with AI counselors around the clock, and
get personalized guidance on where to apply and how. The page collects early-access emails and shows
off what's coming.

It's a single, self-contained page — pure HTML, CSS, and a sprinkle of vanilla JavaScript over a
starry cosmic backdrop. No build step, no framework, no fuss. Open it and it just works. (We like to
think it's out of this world. Okay, we'll stop.)

![Acceptly AI hero](docs/media/desktop-hero.png)

---

## ✨ What's inside

- **Cosmic landing hero** — animated glowing logo, an `Orbitron` display title, and a drifting
  two-layer starfield built entirely from inline SVG (no image downloads).
- **Early-access signup** — an email capture form wired to [EmailJS](https://www.emailjs.com/), so
  signups land in your inbox with zero backend to host or babysit.
- **Feature preview cards** — One-Click Applications, 24/7 AI Counselors, and Personalized Guidance,
  each with a hover lift and glass-morphism styling.
- **About modal** — a Bootstrap modal explaining the product, its features, and how to get in touch.
- **Share button** — copies the site link to the clipboard with a graceful fallback for older
  browsers, plus a little toast to confirm.
- **Fully responsive** — from ultrawide desktops down to small phones, with the signup field
  gracefully stacking on the tiniest screens.

### Recently polished

- 🔎 **SEO + social cards** — description, keywords, Open Graph, and Twitter meta so shared links
  look sharp, plus a self-contained SVG favicon.
- ♿ **Accessibility** — proper form label, `aria-label`s on the icon-only buttons, and a
  `prefers-reduced-motion` mode that calms every animation for folks who'd rather not have the room spin.
- 💾 **Returning-visitor memory** — once you've joined the beta, a quick `localStorage` check greets
  you back instead of asking again.
- 🛟 **Graceful degradation** — if EmailJS ever fails to load, the form falls back to a prefilled
  `mailto:` so no signup slips through the cracks.

---

## 🖼️ A quick look

| Desktop | Mobile | About modal |
| :---: | :---: | :---: |
| ![Desktop](docs/media/desktop-hero.png) | ![Mobile](docs/media/mobile.png) | ![Modal](docs/media/info-modal.png) |

The full page, features and all:

![Full page](docs/media/desktop-full.png)

---

## 🚀 Getting started (yes, it's this easy)

You need exactly **one** thing: a way to serve static files. Because the page pulls fonts and
Bootstrap from CDNs and posts to EmailJS, you'll want to serve it over `http://` rather than opening
the file directly (a couple of browser features are shy about `file://`).

### Option 1 — Python (already on most machines)

```bash
git clone https://github.com/waleedsworld/aureate-for-all-domains-master.git
cd aureate-for-all-domains-master
python3 -m http.server 8000
```

Now visit **http://localhost:8000** and you're in orbit. 🛰️

### Option 2 — Node

```bash
npx serve .
# or
npx http-server -p 8000
```

### Option 3 — VS Code

Install the **Live Server** extension, right-click `index.html`, and hit _Open with Live Server_.

---

## 🛠️ Configure the signup form

The email capture uses EmailJS. The keys live at the top of the inline `<script>` in `index.html`:

```js
const EMAILJS_PUBLIC_KEY  = "…";  // publishable, client-side by design
const EMAILJS_SERVICE_ID  = "…";
const EMAILJS_TEMPLATE_ID = "…";
```

To point it at **your** inbox, create a free [EmailJS](https://www.emailjs.com/) account, make a
service + template, and swap in your own IDs. (EmailJS public keys are meant to live in the browser —
they can only send using templates you've defined, so there's no secret to leak here.) No template?
No worries — the form quietly falls back to a `mailto:` link.

---

## 📁 Project structure

```
.
├── index.html    # the whole page — markup + inline signup/share logic
├── style.css     # cosmic theme, animations, responsive rules
├── docs/media/   # screenshots used in this README
├── LICENSE
└── README.md
```

## 🧰 Built with

- Plain **HTML5 / CSS3 / vanilla JS** — no framework, no bundler
- **Bootstrap 4** for the grid + modal
- **Google Fonts** — Orbitron & Exo 2
- **Material Icons**
- **EmailJS** for backend-free email capture

---

## 🌐 Live demo

**Deploying soon.** It's a static site, so it'll happily live on any static host (GitHub Pages,
Cloudflare Pages, Netlify — take your pick).

## 📄 License

Released under the terms in [LICENSE](LICENSE).
