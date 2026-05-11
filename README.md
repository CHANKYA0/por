# Aarav Studio Portfolio

A complete, responsive, multi-page personal portfolio website inspired by enterprise-style information hierarchy and call-to-action placement, redesigned as an original personal brand experience.

## Pages

- `index.html` — homepage with hero, highlights, service snapshot, featured projects, and CTA
- `about.html` — background, approach, values, and workflow
- `services.html` — detailed service offerings and recommendation CTA
- `projects.html` — selected portfolio/project case studies
- `contact.html` — Netlify-ready inquiry form
- `thank-you.html` — form success page
- `404.html` — custom not-found page

## Netlify Deployment

This project is ready to deploy as a static site on Netlify.

1. Push the repository to GitHub, GitLab, or Bitbucket.
2. Create a new Netlify site from the repository.
3. Use the following settings:
   - Build command: leave empty
   - Publish directory: `.`
4. Deploy the site.

The included `netlify.toml` sets the publish directory, security headers, and fallback redirects. The contact form uses Netlify Forms through `data-netlify="true"`.

## Run Locally

Because this is a static website, you can open `index.html` directly in a browser or serve it locally:

```bash
python3 -m http.server 4173
```

Then visit `http://127.0.0.1:4173/`.
