# The Framework – website

## What it is
A single self-contained file: **index.html** contains all HTML, CSS, JavaScript, fonts (system fonts) and images. Nothing else is needed for the site itself to display, so it cannot lose its styling if folders get flattened on upload.
No framework, no build step. Inner pages use URL hashes (`/#mentorship`).

## Files
- `index.html` – the whole website. Your settings (links, IDs) are near the top of its script: look for `var C={`.
- `og-image.jpg` – picture shown when the site is shared (optional).
- `netlify/functions/subscribe.js`, `api/subscribe.js` – newsletter function (Netlify / Vercel). Optional; only the newsletter needs them.
- `_headers`, `vercel.json`, `netlify.toml`, `robots.txt`, `sitemap.xml`.

## Deploy
1. Unzip. Upload **everything inside the folder** to the top level of your GitHub repository (so `index.html` sits at the top).
2. Netlify: connect the repository, build command empty, publish directory `.`
3. Add your domain in Netlify, Domains. Replace `https://www.yourdomain.com` in `index.html`, `robots.txt`, `sitemap.xml`.

## Settings to fill in (`var C={...}` in index.html)
- `whop` ($65 The Trader’s Framework checkout) and `course` ($30 Framework Mentorship checkout) – currently `#`.
- `pixel` – optional Meta Pixel ID (loads only after the visitor accepts cookies).
- `newsletter` – leave as `/api/subscribe`.

## Newsletter (Brevo)
Create a Brevo account, a contact list, and a **Restricted** API key with **Contacts = All** and everything else None. In Netlify, Site configuration, Environment variables: add `BREVO_API_KEY` and `BREVO_LIST_ID`, then redeploy.

## Not included
No Google Analytics / Tag Manager code. The YouTube auto-feed is not built (the three videos are fixed in the script).
