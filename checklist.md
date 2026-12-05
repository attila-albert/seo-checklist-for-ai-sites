# Pre-launch SEO checklist

## Indexability
- [ ] `/robots.txt` exists, does not block the site, links the sitemap
- [ ] `/sitemap.xml` lists every public page, absolute URLs
- [ ] No `noindex` left from staging
- [ ] Each page has `<link rel="canonical">` to its own clean URL
- [ ] HTTP redirects to HTTPS; one host (www or not) redirects to the other

## Every page
- [ ] Unique `<title>` under 60 characters
- [ ] Unique meta description under 155 characters
- [ ] Exactly one h1
- [ ] `og:title`, `og:description`, `og:image` (1200x630)
- [ ] `lang` attribute on `<html>`

## Rendering
- [ ] View source shows the main text (not only an empty root div)
- [ ] Navigation uses `<a href>`

## Speed
- [ ] Images in modern formats, with width/height set
- [ ] Below-the-fold images `loading="lazy"`
- [ ] At most two font families, `font-display: swap`

## Structured data
- [ ] JSON-LD validates in the Rich Results test
- [ ] FAQ markup only for questions actually shown on the page

## Content
- [ ] Prices, platforms and key facts written as text, not only in images
- [ ] Each page answers one clear question within the first paragraph
- [ ] 404 page returns status 404
