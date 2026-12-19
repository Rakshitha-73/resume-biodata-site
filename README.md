# Multi-Page Resume & Bio-data Website

A clean, responsive, multi-page website containing **Home**, **Resume**, **Bio-data**, **Projects**, and **Contact** pages built with **HTML5, CSS3, JavaScript (ES6), and jQuery 3.7.1**.

## Pages Included

- `index.html` — Landing overview with stats, portrait card, and links to Resume & Bio-data.
- `resume.html` — Interactive Resume with filterable animated skill bars, collapsible experience highlights, JSON export, and A4 `@media print` styling.
- `biodata.html` — Formal Bio-data sheet with personal details, contact info, academic table, family background, live section search, collapsible panels, summary copy, and signed declaration.
- `projects.html` — Filterable project showcase with accessible detail modal.
- `contact.html` — Direct contact cards with copy buttons, jQuery-validated contact form (demo mode saved to `localStorage`), and FAQ accordion.

## Personalizing Your Details

1. **Quick Preview:** Click **Customize** in the navigation bar on any page to update your name, role, email, phone, location, DOB, languages, address, and summary (persists in browser `localStorage`).
2. **Permanent Edit (Recommended before hosting):** Open `js/data.js` and edit `window.DEFAULT_PROFILE` to replace the sample profile (**Ananya Rao**) with your own details, experience, education, family information, and projects.
3. **Portrait & Signature:** Replace `assets/avatar.svg` and `assets/signature.svg` with your own image or SVG files (keeping the same filenames or updating the `src` paths in the HTML).

## Running Locally

You can open `index.html` directly in a browser, or serve the folder locally with Node.js:

```powershell
npx serve .
```

## Hosting on a Cloud Platform

This site has **zero build steps** and works on any static cloud host.

### Option 1: Vercel (CLI)
```powershell
npx vercel --prod
```
*(You'll be prompted to sign in once, then Vercel gives you a live HTTPS URL.)*

### Option 2: Netlify Drop (Fastest, no CLI)
1. Go to https://app.netlify.com/drop
2. Drag and drop this entire `resume-biodata-site` folder onto the page.
3. Your site goes live immediately on an `https://*.netlify.app` URL.

### Option 3: Cloudflare Pages
1. Run `npx wrangler pages deploy . --project-name=resume-biodata` (or upload the folder in the Cloudflare dashboard under **Workers & Pages → Upload assets**).

### Option 4: GitHub Pages
1. Push this folder to a public GitHub repository.
2. Go to **Settings → Pages → Build and deployment**.
3. Select **Deploy from a branch** → `main` → `/ (root)` and click **Save**.
