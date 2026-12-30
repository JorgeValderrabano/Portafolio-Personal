# Jorge Valderrabano — Portfolio and CV

[jorge.virtualder.mx](https://jorge.virtualder.mx/) is a bilingual portfolio and CV covering web development, digital operations, and content creation.

## Features

- Spanish and English versions with separate CV links on Google Drive. The browser remembers the selected language.
- Professional profile, availability, skills, 10 education and certification entries, 7 work experience entries, and contact links.
- 18 current projects and 61 additional projects with independent category filters and automatic counts, plus 5 curated GitHub projects.
- Responsive navigation, an animated ASCII canvas, scroll animations, draggable and resizable cards, and a certificate viewer.
- A local analytics view at `#analytics`. It reads events stored in the current browser's localStorage and does not aggregate traffic across visitors.

## Local preview

Open `index.html` in a browser. The site uses HTML, CSS, and vanilla JavaScript with no build step or package installation. Fonts and icons load from Google Fonts and Font Awesome over the internet.

## Updating the site

| File or folder | What to edit |
| --- | --- |
| `index.html` | Section markup, default Spanish text, language-specific CV links, and filter buttons |
| `script.js` | Spanish and English translations, project lists, rendering, filters, and interactions |
| `styles.css` | Colors, typography, layouts, animations, and responsive rules |
| `img/` | Project screenshots in PNG and WebP |
| `media/` | Education and employer logos and certificate images |
| `Foto.png`, `favicon.png` | Profile photo and site icon |
| `CNAME` | Custom domain for GitHub Pages |

For text marked with `data-i18n`, update the default Spanish copy in `index.html` and the matching keys under `translations.es` and `translations.en` in `script.js`.

To add a project, follow an existing entry in `currentProjects`, `projects`, or `githubProjects`. For a new category, add the matching filter button and translations. Check both languages, project links, filters, and mobile layout before publishing.

## Deployment

[GitHub Actions](.github/workflows/static.yml) publishes the repository root to GitHub Pages on pushes to `master`. The workflow can also be run manually from the Actions tab.
