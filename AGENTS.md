# Working on balham.org

Read [README.md](README.md) for the source map, preview commands, publishing setup and known quirks.

- `docs/` is the Jekyll source and GitHub Pages publishes it from `master`. Keep maintainer documentation at the repository root, outside the published source.
- Edit `docs/_data/businesses.yml` for the directory and `docs/_data/events.yml` for events. The public JSON snapshot at `docs/data/businesses.json` is independent of the rendered directory.
- When changing a listed name or removing a listing, check `docs/_data/featured.yml` and verify the resulting home-page link and destination anchor. Preview date changes with a fresh build because the events page filters at build time.
- Keep generated output and local Bundler files out of the publishing source. Preserve existing permalinks and redirects unless the task changes them.
