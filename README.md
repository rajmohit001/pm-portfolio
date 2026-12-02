# Mohit Raj — product portfolio

Static site: plain HTML and CSS, no build step. Netlify publishes the repo root (see `netlify.toml`).

- `index.html` — home page, laid out as a page of search results
- `reputation-bureau/`, `online-reputation/`, `measurement/` — case studies
- `how-i-work/` — principles and working method

The site is kept out of search engines for now. To make it public, delete `robots.txt`, delete the `[[headers]]` block in `netlify.toml`, and remove the `<meta name="robots" content="noindex, nofollow">` line from each page.
