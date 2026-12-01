# consulting-website

A simple, static landing page for an independent consulting business.
No build step and no dependencies.

## Files

- `index.html` – the page
- `styles.css` – all styles (colours are CSS variables at the top)
- `vercel.json` – Vercel settings (clean URLs and basic security headers)

## Run locally

Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

## Deploy to Vercel

1. Go to [vercel.com/new](https://vercel.com/new) and import this repository.
2. Framework Preset: **Other**.
3. Leave Build Command and Output Directory empty.
4. Click **Deploy**.

Every push to `main` will redeploy the site.

## Edit the content

Replace the sample text in `index.html`: business name, services, testimonial and contact details.
The site uses a dark theme. To change colours, edit the variables at the top of `styles.css`.
