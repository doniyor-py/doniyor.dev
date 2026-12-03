# doniyor.dev

Personal portfolio site of Doniyorbek Mekhmonov, a software engineer in London. It covers who I am, the projects I've built (with short case studies) and how to get in touch.

The site is plain static HTML and CSS with a small amount of progressive-enhancement JavaScript. There is no framework, no build step and no package manager.

## Structure

```
index.html              Home: intro, links and the contact form
about/                  About me, hire card and tech stack
certifications/         Certificates with verification links
work/index.html         All projects
work/<project>/         One case study per project
contact/thanks/         Thank-you page the contact form (Formspree) returns to
404.html                Not-found page
docs/                   CV (PDF), linked from the hero and footer
assets/css/site.css     The only stylesheet (dark and light themes)
assets/js/site.js       Theme toggle, scroll effects, email copy button
assets/fonts/           Self-hosted Geist variable font + licence (OFL)
assets/img/             AVIF/WebP images in responsive sizes
_headers, _redirects    Netlify response headers and redirects
sitemap.xml, robots.txt Search engine files
```

A short inline script in each page's `<head>` applies the saved or system theme before first paint, so the page never flashes the wrong theme.

## Running locally

Any static file server works:

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

To have `_redirects` and `_headers` applied as well, use the Netlify CLI:

```sh
npx netlify-cli dev
```

## Deployment

The site deploys on Netlify from the `main` branch: every push publishes the repository root as-is. DNS for `doniyor.dev` is managed in Cloudflare and points at Netlify.

When adding or renaming a page, update `sitemap.xml` and add a redirect in `_redirects` for any URL that moves.
