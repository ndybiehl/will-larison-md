# Will G. Larison, MD — Personal Website

A clean, clinical single-page static website for **Will G. Larison, MD**, a board-certified diagnostic radiologist in Portland, Oregon, subspecialized in abdominal imaging.

## Stack
- Pure static HTML/CSS/JS — **no build step required**
- Single self-contained `index.html` (fonts loaded from Google Fonts)
- `404.html` custom not-found page
- Accessible, responsive, with `Physician` JSON-LD structured data for SEO

## Sections
Hero · About · Areas of Expertise · Education & Training · Affiliations & Memberships · Locations & Scheduling

## Deploy (DigitalOcean App Platform — Static Site)
1. Push this repo to GitHub.
2. In DigitalOcean → **Apps → Create App → GitHub**, select this repository / `main` branch.
3. App Platform auto-detects it as a **Static Site**. Set:
   - **Build command:** _(leave empty)_
   - **Output directory:** `/`
4. Create resources → deploy. The site is served at the generated `*.ondigitalocean.app` URL.

## Editing content
All copy lives directly in `index.html`. Update text, phone numbers, or locations inline. To swap the "WL" monogram for a real headshot later, replace the `.mono-card` block in the hero with an `<img>`.

---
Informational profile only — not medical advice.
