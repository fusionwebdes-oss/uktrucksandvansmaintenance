# Deploying this site to Cloudflare Pages

This repository is a static maintenance page for UK Trucks & Vans. To deploy it on Cloudflare Pages:

1. Create a Git repository (GitHub, GitLab, Bitbucket) and push this project.
2. In the Cloudflare dashboard go to **Pages** → **Create a project** and connect your repository.
3. For a static HTML site use the following settings:
   - **Framework preset**: None
   - **Build command**: *leave blank*
   - **Build output directory**: `/` (root)
4. Start the deployment. Cloudflare Pages will serve `index.html` from the repository root.

Notes:
- External assets (Google Fonts, Font Awesome) are loaded via CDN and will work normally.
- If you want to serve from a subdirectory, set the *Build output directory* accordingly.
- To use a custom domain, add it in the Pages project settings and follow DNS verification steps.

If you'd like, I can:

- Add a `.gitignore` and basic CI config.
- Configure a `404.html` or custom headers.
