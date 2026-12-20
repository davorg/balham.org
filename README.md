# balham.org

[Balham.org](https://balham.org/) is an independent guide to Balham, south-west London. It publishes a business directory, an events list, local history and a page about *Balham: Gateway to the South*. Jekyll builds the static site from [`docs/`](docs/) using [Minimal Improvements v0.6.1](https://github.com/davorg/minimal-improvements/releases/tag/v0.6.1), a fork of Minimal Mistakes.

## Where to make changes

| Change | Source |
| --- | --- |
| Home copy, featured cards and legacy redirects | [`docs/_pages/index.md`](docs/_pages/index.md) |
| Business listings and directory template | [`businesses.yml`](docs/_data/businesses.yml) and [`docs/_pages/directory/index.md`](docs/_pages/directory/index.md) |
| Event listings and date filtering | [`events.yml`](docs/_data/events.yml) and [`docs/_pages/events/index.md`](docs/_pages/events/index.md) |
| Featured selections and their order | [`featured.yml`](docs/_data/featured.yml) |
| History and Gateway articles | [`docs/_pages/history/index.md`](docs/_pages/history/index.md) and [`docs/_pages/gateway/index.md`](docs/_pages/gateway/index.md) |
| Main menu, including the external Merch link | [`navigation.yml`](docs/_data/navigation.yml) |
| Site metadata, theme, plugins, analytics, ads and footer notice | [`docs/_config.yml`](docs/_config.yml) |
| Site-wide styles, favicons and domain-sale link | [`main.scss`](docs/assets/css/main.scss) and [`docs/_includes/`](docs/_includes/) |

Jekyll renders Markdown and Liquid in the `_pages` collection into static HTML. The existing pages use the theme's `single` layout and declare their public paths with `permalink`. `main.scss` imports the theme styles before applying local overrides and builds to `/assets/css/main.css`. The directory has its own inline styles and vanilla JavaScript. Liquid builds the alphabetised category groups and buttons, and JavaScript toggles the groups in the browser. All listings are visible on initial load and with JavaScript disabled.

## Updating listings

- **Businesses.** Add or edit `name`, `category`, `address` and `description` in `docs/_data/businesses.yml`. Reuse an existing category spelling where appropriate, including accents such as `Café`. `tags` are stored for reference and the directory filter uses `category`. Omit `website` when no URL is available. The template treats `website: ''` as present and renders an empty link.
- **Events.** Add or edit `name`, `date`, `location` and `description` in `docs/_data/events.yml`. `link` is optional. Events render in file order. For one-off events, use a quoted date and time with a UTC offset, for example `"2030-05-25 10:00 +01:00"`, and check the rendered listing. The template displays the original value and compares Liquid's `date: "%s"` result against `site.time` during the build. A missing date passes the filter and renders a blank date label. A later build is needed for a one-off event to disappear from the published site.
- **Featured items.** `featured.yml` holds exact names from the other two YAML files. The home page lists businesses before events and follows the order within each list. Missing names are silently skipped. The home page and listing pages derive links and anchors from each name with Liquid's `slugify`. Update the featured name when renaming a listing, and check that the new fragment is unique on its destination page. Remove expired picks from `featured.yml` as well, since the home page does not apply the events page's date filter.
- **Older exports and styles.** [`docs/data/businesses.json`](docs/data/businesses.json) is a separate, older snapshot with different entries and values. Jekyll still copies it to `/data/businesses.json`. The site templates use the YAML and have no references to that JSON file or to the two stylesheets in `docs/css/`. Check public URL usage before removing any of these files.

## Preview locally

Use Ruby and Bundler. The repository has no Gemfile, so the example creates a temporary bundle and keeps generated output outside the checkout. This setup built successfully with Ruby 3.3.4 and `github-pages` 233. The initial install needs access to RubyGems and Jekyll fetches the pinned theme from GitHub during the build. [GitHub Pages dependency versions](https://pages.github.com/versions/) · [GitHub Pages local testing guide](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll)

From the repository root, run these commands in a shell.

```sh
balham_source="$PWD/docs"
balham_preview=$(mktemp -d)
cd "$balham_preview"
cat > Gemfile <<'GEMS'
source 'https://rubygems.org'
gem 'github-pages', group: :jekyll_plugins
gem 'webrick'
GEMS
bundle install
PAGES_REPO_NWO=davorg/balham.org bundle exec jekyll serve \
  --source "$balham_source" --destination "$balham_preview/_site"
```

Open `http://127.0.0.1:4000/`. For a one-time production build, replace `serve` with `build` and add `JEKYLL_ENV=production` before `bundle exec`. Production mode can load configured analytics. The empty `baseurl` keeps generated links at the root of the host, matching the live domain and the site's root-relative links.

There is no checked-in test suite. For content changes, check the edited listing and any home-page card that links to it. Verify category buttons in the browser after directory changes. For theme or routing changes, check all five public pages, the compiled stylesheet, `/sitemap.xml` and a legacy redirect such as `/old-index.html`.

## Publishing and integrations

GitHub Pages is configured to deploy from the `master` branch and `/docs` folder of `davorg/balham.org`. A push to the publishing branch triggers the Pages build. Check **Settings → Pages** for the source and **Actions** for build and deployment status. The [live site](https://balham.org/) uses the domain in [`docs/CNAME`](docs/CNAME). Preserve that file and the `url` in `_config.yml` when changing unrelated content. There is no repository-managed deployment workflow.

- `jekyll-redirect-from` generates the old URL redirects listed in the home page front matter. `jekyll-sitemap` generates `/sitemap.xml`, which [`robots.txt`](docs/robots.txt) advertises.
- [`head/custom.html`](docs/_includes/head/custom.html) defines the icon links and web manifest. [`footer/custom.html`](docs/_includes/footer/custom.html) supplies the fixed Afternic domain-sale link. The suggestion email uses the theme's `footer.notice` setting with the local `.footer-cta` class. The empty `post_pagination.html` override suppresses previous and next links between documents in the `pages` collection. [Theme footer notice documentation](https://github.com/davorg/minimal-improvements/blob/v0.6.1/docs/_docs/05-configuration.md#footer-notice)
- Google Analytics and AdSense are configured in `_config.yml`. AdSense is disabled and the named units have no page placements. To place a unit, use the theme's `adsense.html` include in the desired location. A sidebar block can reference a local include containing the ad units. The theme renders ads only in production by default. [Theme AdSense documentation](https://github.com/davorg/minimal-improvements/blob/v0.6.1/docs/_docs/05-configuration.md#google-adsense)
- The history page loads images from Wikimedia Commons and includes attribution in the captions. The Gateway page embeds two YouTube videos. Merch and the domain-sale listing are external links.

### Theme follow-up

When a released version of Minimal Improvements includes either feature, update the theme pin and replace the corresponding override.

- Disable previous and next links for the `pages` collection through front matter defaults, then remove the empty [`post_pagination.html`](docs/_includes/post_pagination.html). [Minimal Improvements issue #14](https://github.com/davorg/minimal-improvements/issues/14)
- Configure the existing icon and manifest files in `_config.yml`, then remove [`head/custom.html`](docs/_includes/head/custom.html) if it has no remaining markup. Verify that the generated asset links resolve. [Minimal Improvements issue #15](https://github.com/davorg/minimal-improvements/issues/15)

## Known quirks

- The event `date` field doubles as display text and a filter input. Liquid can extract a single timestamp from prose containing a full date. A fresh build after Balham Market's first date dropped its listing while leaving its home-page card linked to `/events/#balham-market`. Other prose such as `Every Sunday` can pass through the date filter unchanged and survive the string comparison. Check recurring listings and their featured anchors after rebuilding.
- The directory and events data give different weekdays for the farmers' market. Check the organiser's schedule before changing either entry. The history and Gateway pages also give different years in their accounts of the sketch. Check the source when editing that timeline.
- The custom head links to `favicon-16x16.png`, `favicon-32x32.png` and `safari-pinned-tab.svg`, which are missing from the checkout. The `.ico`, Apple touch icon and manifest icons are present.
