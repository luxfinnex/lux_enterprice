# Lux EnterPrice

This project is built with the Fusion Starter template and includes a React + Express application with Tailwind CSS styling.

## Deployment

The repository is configured to work with [Netlify](https://www.netlify.com/) or [Vercel](https://vercel.com/). It also has a GitHub Action to publish the front‑end to GitHub Pages, and an additional Action for Netlify.

### Netlify (recommended free host with backend support)

1. Create a free Netlify account and connect your GitHub repository.
2. Netlify will detect the `netlify.toml` configuration.
3. Set environment variables (if needed) in the Netlify dashboard:
   - `NODE_ENV=production` (optional, already defaulted)
   - any API keys or other secrets your app uses.
4. When you push to `main`, Netlify will run:
   ```bash
   npm run build:client
   ```
   and publish the contents of `dist/spa`, while the `/api/*` paths
   are routed to the serverless function defined in `netlify/functions/api.ts`.
5. Your site will be available at `https://<random-name>.netlify.app/` by default.
   You can change the subdomain or add a custom domain in the Netlify dashboard.

### GitHub Pages (frontend only)

A workflow already publishes `dist/spa` to the `gh-pages` branch.

- The Pages URL will be: `https://<your-username>.github.io/lux_enterprice/`.
- This does **not** include the backend; use Netlify/Vercel for full functionality.

### Vercel

Follow standard Vercel setup for Next.js/React apps. The Express server
will run as a serverless function under `/api`.

## SEO & Indexing

- The `index.html` contains metadata for search engines (title, description,
  Open Graph tags).
- A basic `sitemap.xml` and `robots.txt` are provided under `public/`.
  Search engines will crawl and index the site automatically once it's
  accessible.

  You can also submit the site URL to Google Search Console or Bing Webmaster
  Tools for faster indexing.

## Local development

```bash
pnpm install
pnpm dev
# visit http://localhost:8080
```

## Building

```bash
pnpm build          # builds client + server
pnpm build:client   # client only
pnpm build:server   # server only
```


## Notes

- To make the GitHub Pages or any Netlify/Vercel URL live publicly, the
  repository must be public or the hosting platform must be configured to
  serve from a private repo.
- For a custom domain like `luxenterprise.com`, register it with a registrar
  and add the appropriate DNS records pointing to Netlify/Vercel.
