# Local development

## Docker (recommended)

Requires Docker Desktop (and WSL on Windows).

```bash
docker compose up           # serves at http://localhost:8080
docker compose up --build   # rebuild after editing Dockerfile / Gemfile
```

Port is set in `docker-compose.yml`.

## Native (Ruby + Python)

Needs Ruby + Bundler + Python/Jupyter + ImageMagick on `PATH`.

```bash
bundle install
bundle exec jekyll serve --lsi   # http://localhost:4000
bundle exec jekyll build --lsi   # builds into _site/
```

`--lsi` is required for related-posts. ImageMagick is required by `jekyll-imagemagick` for responsive WebP generation.

## Formatting

Prettier (with the Shopify Liquid plugin) is enforced in CI:

```bash
npx prettier . --check
npx prettier . --write
```

Pre-commit hooks (whitespace, EOF, YAML, large-file guard) are configured in `.pre-commit-config.yaml` — install locally with `pre-commit install`.

## Deployment

Automatic. `.github/workflows/deploy.yml` builds and pushes to `gh-pages` on every push/PR to `master`. Do not run `bin/deploy` manually — it conflicts with the CI deploy.
