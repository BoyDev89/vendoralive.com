# Vendora Live — Coming Soon

This is the first public-facing Vendora Live page. The responsive static site lives in `apps/web/public/`, separate from the in-progress web app source.

## Preview locally

Run the local static server from this folder:

```sh
node preview-server.cjs
```

Then open `http://localhost:5500`. The preview serves the landing page and its local image assets from `apps/web/public/`.

## Deploy to Vercel

Import this folder as a project in Vercel. The root and `apps/web/` Vercel configs both skip package installation and publish `apps/web/public/`, so the coming soon page works whether the Vercel Root Directory is the repository or `apps/web`. The app dependencies remain paused while the landing page is deployed. A custom domain can be connected in Vercel project settings after deployment.

The page is intentionally self-contained, so edits to `index.html` can be deployed without a package install or build step.
# vendoralive.com
