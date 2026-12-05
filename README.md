# SEO checklist for AI-built sites

AI coding agents build good-looking sites fast and routinely skip the parts search engines (and AI answer engines) need: titles, canonical URLs, sitemaps, real text in the HTML. This is the checklist I run on every AI-built site before launch, with a prompt to hand the agent.

By Attila Albert, maker of [Ninja Builder](https://ninjabuilder.app), a desktop app with agents that build and check sites like these.

## The prompt

> Audit this site against `checklist.md`. For each item answer pass / fail / not applicable with the file and line. Fix only the failures, one commit per section. Do not change visible copy without asking.

## Checklist

See [`checklist.md`](checklist.md). Sections:

1. **Indexability**: robots.txt, sitemap.xml, no stray `noindex`, canonical tags.
2. **Every page**: unique title (under 60 characters) and meta description (under 155), one h1, Open Graph image.
3. **Rendering**: the main text is in the HTML the server sends, not only injected by JavaScript.
4. **Speed**: images sized and lazy-loaded, fonts limited, Largest Contentful Paint under 2.5 s on mobile.
5. **Structure**: clean URLs, internal links between related pages, breadcrumbs on deep pages.
6. **Structured data**: Organization, SoftwareApplication or Product, FAQ where real.
7. **AI answer engines**: plain-language answers near the top of pages, specific facts (prices, platforms, limits) written as text.

## Common AI-agent mistakes

- Single-page app with every route returning the same title.
- `<div onclick>` instead of links, so crawlers cannot follow navigation.
- Placeholder copy ("Lorem ipsum", "Your tagline here") shipped to production.
- Huge hero images exported at 4000 px.

## License

MIT
