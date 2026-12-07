# Vendora Live — Coming Soon

This is the first public-facing Vendora Live page. It is a responsive static site with no framework, build step, or environment variables.

## Preview locally

Run the local static server from this folder:

```sh
node preview-server.cjs
```

Then open `http://localhost:5500`. The preview serves the landing page and its local image assets.

## Deploy to Vercel

Import this folder as a project in Vercel and use the default static-site settings (no build command and no output directory). Vercel will serve `index.html` at the project URL. A custom domain can be connected in the Vercel project settings after deployment.

The page is intentionally self-contained, so edits to `index.html` can be deployed without a package install or build step.
# vendoralive.com
