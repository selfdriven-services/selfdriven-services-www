# selfdriven.services

The selfdriven Services website as a Jekyll site for GitHub Pages, converted from the Webflow export and restyled in the shared selfdriven.* look (same stylesheet and section vocabulary as selfdriven.institute, selfdriven.foundation and selfdriven.community).

## Deploy

1. Push this repository to GitHub.
2. Settings → Pages → *Deploy from a branch* → `main` → `/docs`.
3. Check the preview at `https://<org>.github.io/<repo>/`. `url` and `baseurl` are deliberately not set in `docs/_config.yml`; GitHub Pages supplies them, and every internal link uses `relative_url`, so the site works at the project URL and at the custom domain without changes.
4. At cutover, add the custom domain in Settings → Pages (this writes `docs/CNAME`) and repoint DNS from Webflow to GitHub Pages.

Local preview: `bundle install && bundle exec jekyll serve -s docs`.

## Layout

```
docs/
  _config.yml                 site settings, contact email (banner and footer mailto links)
  _layouts/services.html      shell: head, header, main, footer
  _includes/                  header, footer, "Get in Touch" banner, arrow icon
  _data/team.yml              team members, in display order
  index.html                  /
  specialist.html             /specialist
  team.html  contact.html     /team  /contact
  404.html  robots.txt
  assets/css/style.css        shared base + "selfdriven.services additions" block at the end
  assets/img/                 logo, diagram, photos/ (web-sized JPEG), team/ (square portraits)
```

URLs are unchanged from Webflow: `/specialist`, `/team`, `/contact`.

## Editing

- **Team**: edit `docs/_data/team.yml`; portraits are square JPEGs in `assets/img/team/`.
- **Contact address**: `contact_email` in `_config.yml` feeds the orange banner and the footer; the contact page link and the postal address are in `contact.html`.
- **Styles**: only touch the `selfdriven.services additions` block at the end of `style.css`; everything above it is the shared base.

The site has no forms and no scripts.

## Not carried over

- `community.html`: a placeholder page ("X.", "XXX") that nothing links to.
- `styleguide.html` (Webflow template style guide) and `401.html` (Webflow password page).
- Webflow CSS/JS, the Brockmann font files, responsive image variants (the 19 MB export is now about 1.3 MB of images).
- The hidden hero statistics slider and the hidden Facebook/Instagram placeholders on team cards.
