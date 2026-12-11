# annyg.github.io

Personal academic site for **Anders B. Nygaard** — biomedical researcher and data-science consultant — served at <https://www.anythings.no>.

Built on the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme.

## Local development

Docker (recommended):

```bash
docker compose up           # serves at http://localhost:8080
```

Native Ruby:

```bash
bundle install
bundle exec jekyll serve --lsi
```

Deployment is automatic via `.github/workflows/deploy.yml` on push to `master`.
