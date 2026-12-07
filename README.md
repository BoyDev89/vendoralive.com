# Vendora Live — Coming Soon

This is the first public-facing Vendora Live page. The responsive static site lives in the root `public/` directory, separate from the in-progress web app workspace.

## Preview locally

Run the local static server from this folder:

```sh
node preview-server.cjs
```

Then open `http://localhost:5500`. The preview serves the landing page and its local image assets from `public/`.

## Deploy to Vercel

Import this folder as a project in Vercel. The included `vercel.json` skips package installation and publishes only `public/`; the unfinished app workspace is not part of this coming soon deployment. A custom domain can be connected in the Vercel project settings after deployment.

The page is intentionally self-contained, so edits to `index.html` can be deployed without a package install or build step.
# vendoralive.com
