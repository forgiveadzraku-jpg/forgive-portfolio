# Forgive Kwame Adzraku — Portfolio Site

A sleek, single-page personal website for **Forgive Kwame Adzraku, Senior Data Analyst**.
Dark theme with maroon &amp; gold accents (matching the CV), built as one self-contained
`index.html` file — no build tools, no dependencies.

## Sections

| Section | What it shows |
|---|---|
| **Hero** | Name, title, tagline, and "Hire Me" call-to-action |
| **About** | Professional summary and working philosophy |
| **Skills** | SQL, Python, BI/visualisation, and communication |
| **Experience** | A timeline of roles across EdTech, schools, district education, and agriculture |
| **Education** | MSc, BSc, and PG Diploma |
| **Contact** | Email, location, LinkedIn, and a working contact form |

## How to view it

Double-click `index.html` — it opens in any browser.

## How to put it online (free)

It's a plain static site, so any of these host it for free:

- **GitHub Pages** — *Settings → Pages*, source = `main` branch → live at
  `https://<username>.github.io/<repo>/`.
- **Netlify** / **Vercel** — drag the folder onto their dashboard.

## A few things to personalize (no coding needed)

Open `index.html` in any text editor and search for:

- `Add your LinkedIn URL` — paste your real LinkedIn profile link (replace the `href="#"` too).
- `[phone]` — there's no phone shown by default; add one in the Contact section if you'd like.
- The hero **"FA" monogram** stands in for a photo — to use a real headshot, replace the
  `portrait-card` block with an `<img>`. Just ask and I'll wire it up.

> The contact form opens the visitor's email app with the message pre-filled (no server needed).
> Want submissions to arrive automatically instead? A free form backend takes a couple of minutes to add.

---

Built with plain HTML, CSS, and JavaScript.
