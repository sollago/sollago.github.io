# Website of Sol Lago

Source files of https://sollago.github.io

## Where things are

| What | File |
|---|---|
| Bio, interests, education, links | `content/authors/admin/_index.md` |
| Photo | `content/authors/admin/avatar.jpg` |
| News | `content/home/news.md` |
| Selected publications (homepage) | `content/home/publications.md` |
| All publications | `content/archive/publication.md` |
| Teaching | `content/home/teaching.md` |
| Contact | `content/home/contact.md` |
| CV | `static/uploads/resume.pdf` |
| Layout and style | `assets/scss/custom.scss` |
| Colors of the top bar and sections | `data/themes/theme.toml` |
| Corrected template files (avoid a `.Path` warning from `hugo`) | `layouts/index.json`, `layouts/partials/site_head.html`, `layouts/partials/widget_page.html` |

The `docs` folder is the finished website. It is created by `hugo`, so don't edit it by hand.

## Preview

```
hugo server
```

Then open http://localhost:1313. Stop with Ctrl+C.

## Publish

```
hugo
git add -A
git commit -m "Describe the change"
git push
```

Built with [Hugo](https://gohugo.io) (version 0.117.0 extended) and the Academic template by Wowchemy, now [Hugo Blox](https://hugoblox.com).
