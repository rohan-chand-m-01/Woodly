# Woodly

A responsive furniture storefront demo built with React, Vite, Framer Motion, and Lucide icons.

## Start locally

```bash
npm install
npm run dev
```

To build and preview the production bundle:

```bash
npm run build
npm run preview
```

## Deploy on Vercel

1. Import `rohan-chand-m-01/Woodly` from GitHub in Vercel.
2. Keep the project root as `./` and the framework preset as **Vite**.
3. Use the detected defaults, or set install command `npm ci`, build command `npm run build`, and output directory `dist`.
4. Leave environment variables empty; this demo does not require any.
5. Deploy, then open the generated URL and confirm the catalog, images, and cart work.

The repository pins Node.js 24 for consistent builds. `vercel.json` sends client-side routes to the Vite entry point.

## Demo features

- Browse and filter furniture collections.
- Search, save favorites, and open product quick views.
- Add items to a cart, adjust quantities, and step through the demo checkout.
- Explore responsive layouts, animated transitions, testimonials, and a newsletter form.

The demo order and newsletter form are client-side only. Furniture photos and fonts load from Unsplash and Google Fonts.
