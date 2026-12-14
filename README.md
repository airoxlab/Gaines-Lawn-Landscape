# Gaines Lawn & Landscape

One-page sample website for Gaines Lawn & Landscape, a lawn care, landscaping and hardscaping business based in Fredericktown (Knox County), Ohio, serving central Ohio and the surrounding area.

- **Live URL (planned):** https://gaines-lawn-landscape.apps.airoxlab.com/
- **Phone (call or text):** (419) 612-2868
- **Email:** gaineslnl@gmail.com
- **Facebook:** https://www.facebook.com/Gaineslawnandlandscape/

Sections: hero, an "attention to detail" quote from the business's own post, services (lawn care and mowing, mulch beds and edging, landscaping and plantings, hardscaping), dated jobs from the Facebook page, who you'll work with plus the one Facebook review, service area, a free-estimate form that opens a pre-filled text message, and contact. Mobile-first, with a sticky call/text bar on phones, and dark-mode aware.

## Sources

The services, service-area towns, contact details, job captions, review and every photo come from the business's Facebook page (photos include two frames from its videos). The "Landscaper" listing and Fredericktown location are confirmed by its Google Maps listing. No prices, hours or founding year are published consistently anywhere, so the site shows none. One job (August 2024) was designed and installed by another company. The site credits that company and lists only the upkeep Gaines did.

## Structure

- `index.html`: the whole site (inline CSS and JS, Google Fonts Encode Sans Expanded and Golos Text, no build step)
- `img/`: WebP photos, the logo, favicon and touch icon, and `og.jpg` (1200x630) for link previews

## Deploy

Static files, so deploy the folder as is. Canonical, Open Graph and JSON-LD already point to https://gaines-lawn-landscape.apps.airoxlab.com/. Sendra tracking is in place (`sendra-track.py`).
