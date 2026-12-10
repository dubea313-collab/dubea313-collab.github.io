# Andile Tafuma Dube: Portfolio

Personal portfolio website of Andile Tafuma Dube, an Electronics & Communication Engineering student at KPR Institute of Engineering and Technology, focused on embedded systems, PCB design, IoT and robotics.

Live site: https://dubea313-collab.github.io/

## Editing content
All page content is plain HTML in `index.html` (so search engines and link previews can read it without running JavaScript).
Edit the text directly in the matching `<section>`. The small script at the bottom only handles the project/logbook filters,
the image viewer, the theme toggle and the copy buttons.

- New project card: copy an existing `<article class="proj" data-cat="...">` block. `data-cat` must match one of the filter button labels.
- New logbook row: copy a `<tr data-type="...">` row; `data-type` must match a logbook filter label.

## SEO files
- `robots.txt`: allows all crawlers and points to the sitemap.
- `sitemap.xml`: list of public URLs. Update `<lastmod>` when you change the page.
- Structured data (JSON-LD Person / WebSite / ProfilePage) and social preview tags are in the `<head>` of `index.html`.
- Google Search Console verification: paste Google's `google-site-verification` meta tag under the comment marked
  `GOOGLE SEARCH CONSOLE VERIFICATION` in the `<head>` of `index.html`.
- `images/og-card.jpg`: the 1200×630 image shown when the link is shared on LinkedIn, WhatsApp, Facebook or X.
