# Visual Product Matcher

Single-repo Vite + React starter including the in-browser Visual Product Matcher.

## What you get
- Vite + React app
- Tailwind-ready CSS file
- MobileNet-based embedding extraction (client-side)
- Sample dataset of 50 products (`src/data/products.json`)

## Quick start (recommended)

1. Install dependencies:

```bash
npm install
```

2. Run the dev server:

```bash
npm run dev
```

3. Open the URL printed by Vite (usually http://localhost:5173).

## Features implemented
- Image upload (file picker, drag & drop).
- Image URL input — paste an image URL and search by it.
- View uploaded / query image.
- See list of visually similar products with similarity scores.
- Filter results by similarity threshold.
- Product library seeded with 50 sample products (metadata + image URLs).
- Export / Import database (JSON).
- Mobile responsive UI with loading states and basic error handling.

## Deployment (free)
This project deploys easily to Vercel (recommended) or Netlify.

### Vercel
1. Install Vercel CLI (optional) or use the web dashboard.
2. From project root:

```bash
npm run build
```

3. Using Vercel CLI:

```bash
npm i -g vercel
vercel login
vercel
```

When prompted, choose the project root. Vercel will detect the Vite app and deploy on the free tier.

### Notes on hosting
- The client-side model (`@tensorflow-models/mobilenet`) will be downloaded by the user's browser on first load; ensure your site uses HTTPS.
- If images you use are hosted on third-party domains, cross-origin restrictions can affect in-browser canvas operations. Using images served with permissive CORS (like `picsum.photos`) avoids most issues.

