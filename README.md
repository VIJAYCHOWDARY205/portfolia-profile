# Gadde Vijay Pavan Sai Ram: Portfolio

Static site (HTML + Tailwind CDN + vanilla JS). No build step.

## Files
- `index.html`: the whole site
- `images/vijay.jpg`: profile photo

## Customize
Open `index.html`, find the `CONFIG` block near the bottom, and set:
- `github`, `linkedin`, `github-project-1`, `github-project-2`: your URLs
- `resume`: path or link to your resume PDF (e.g. put `resume.pdf` next to index.html and use `"resume.pdf"`)
- `formEndpoint`: a Formspree (or similar) URL so the contact form sends mail directly. Leave empty to open the visitor's email app instead.

## Deploy (free)
- **Netlify**: drag this folder onto app.netlify.com/drop
- **GitHub Pages**: push to a repo, then Settings > Pages > deploy from main branch
- **Vercel**: `vercel` in this folder, or import the repo

## Preview locally
Open `index.html` in a browser (needs internet for the Tailwind and font CDNs).
