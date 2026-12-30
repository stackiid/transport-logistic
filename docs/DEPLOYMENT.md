# Deployment

The public site lives at [stackiid.github.io/transport-logistic/](https://stackiid.github.io/transport-logistic/). The project uses static files. The publishing directory must contain `index.html` directly alongside `pages/`, `assets/`, `scripts/` and `styles/`.

## Publish from the repository

1. Extract the project if necessary. Place the contents of the folder containing `index.html` at the root of [the repository](https://github.com/stackiid/transport-logistic).
2. Run the [browser checks](./TESTING.md) and review the files to be published. Include `sitemap.xml`, `robots.txt` and `assets/social-preview.jpg`.
3. Push the reviewed changes to the branch used for GitHub Pages. For a branch-based setup, select the branch's root directory as the publishing source.
4. After publication, open the home page and [a nested page](https://stackiid.github.io/transport-logistic/pages/services.html) directly. Refresh both and verify that navigation, styles and scripts load.

The outer ZIP folder is for distribution. Publishing it as an extra directory would add another path segment to every page.

## Public URLs

| Resource              | Expected address                                                                                                           |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Home                  | [`/transport-logistic/`](https://stackiid.github.io/transport-logistic/)                                                   |
| Internal page example | [`/transport-logistic/pages/projects.html`](https://stackiid.github.io/transport-logistic/pages/projects.html)             |
| Sitemap               | [`/transport-logistic/sitemap.xml`](https://stackiid.github.io/transport-logistic/sitemap.xml)                             |
| Shared preview        | [`/transport-logistic/assets/social-preview.jpg`](https://stackiid.github.io/transport-logistic/assets/social-preview.jpg) |

The [sitemap](../sitemap.xml) contains the home URL and seven internal pages. Keep the trailing slash for the home page and the `.html` extension for internal pages. Use the same address in the canonical link, `og:url` and the JSON-LD page entry.

Crawlers look for `robots.txt` at the host root. On this GitHub Pages project, the [included file](../robots.txt) is served under `/transport-logistic/`. Host-wide rules belong at `https://stackiid.github.io/robots.txt`. The project sitemap can be submitted directly using its public URL.

## Check a shared link

1. View the source of the page you intend to share. Check that the title and description match its content and that the canonical URL opens that page.
2. Open the address in `og:image` directly. Confirm that it returns the 2400 × 1260 JPEG. Check that `twitter:image` uses the same absolute URL.
3. Confirm that the image dimensions and alternative text match the artwork. Check the shared link after deployment. A platform may reuse a cached preview until it fetches the page again.

The repository's social preview is configured separately in its settings. Use the 1280 × 640 PNG there. The 1000 × 658 WebP is sized for a portfolio card. Only the shared JPEG belongs in this site's metadata.

## Moving the site

If the public base URL changes, update all eight HTML heads, including the JSON-LD identifiers, then revise the sitemap, crawler directives and documentation links. Check one internal page before sharing the new address.
