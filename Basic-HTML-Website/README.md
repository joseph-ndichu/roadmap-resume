# HTML-only portfolio

A 4-page website built with semantic HTML only. No CSS, no JavaScript, no inline styles - Just for fun.
https://roadmap.sh/projects/basic-html-website

## Files

| File | Page | h1 |
| --- | --- | --- |
| `index.html` | Homepage | Frontend Developer |
| `projects.html` | Projects | Projects |
| `articles.html` | Articles | Articles |
| `contact.html` | Contact | Contact |

## Structure

Every page uses the same skeleton so a stylesheet can be added later without touching the markup:

```
header
  site name (link to homepage)
  nav > ul > li > a   (all four pages, aria-current="page" on the active one)
main
  h1 (exactly one per page)
  section / article / aside
footer
  copyright line
```

The homepage follows the mockup: intro, projects list, work experience, education and teacher reviews (`figure` + `blockquote` + `figcaption` + `cite`). The articles page includes an `aside` for complementary links. The contact page has a labelled `form` grouped with `fieldset` and `legend`, plus an `address` block.

All internal links are relative (`.html` files in the same folder), so the site works when opened directly from disk or from any static host.

## SEO / head tags on every page

- `charset`, `viewport`, unique `title`, unique `description`, `author`, `robots`
- `link rel="canonical"` points at the page's permanent URL
- Open Graph: `og:type`, `og:site_name`, `og:title`, `og:description`, `og:url`, `og:locale`
- Twitter card: `twitter:card`, `twitter:title`, `twitter:description`
- `lang="en"` on the root element

`og:image` is deliberately left out because there is no image asset yet. Add it once you have a preview image.

## Preview
These are just basic stuff. I presume you already know how to run such a site. However, for anyone new who's learning the basic stuff, read the message below:
1. Use an editor such as VS Code (Recommended) or an IDE such as PyCharm (for the long-term ride) to edit and run the scripts.
2. Open `index.html` in a browser, or serve the folder with `python3 -m http.server 8000` and visit `http://localhost:8000/`.
