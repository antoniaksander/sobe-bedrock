# Sobe Bedrock

Sobe Agency's WordPress base — Composer-managed WordPress built on
[Roots Bedrock](https://roots.io/bedrock/), pre-wired with the
[Sobe Theme](https://github.com/antoniaksander/sobe-theme). The starting point
for new Sobe client sites.

> Source-available under PolyForm Noncommercial 1.0.0 — free for non-commercial
> use with attribution; commercial use requires permission from Sobe Agency.

## What this is

A clean WordPress install where **core, plugins, and the theme are managed by
Composer**, configuration lives in `.env`, and the document root is `web/`. No
plugins installed by hand, no secrets in the repo — reproducible from
`composer install`.

- **Bedrock base** — Composer-managed WP core (`web/wp`), `.env` config, `web/`
  document root, mu-plugins autoloader.
- **Sobe Theme** — pulled in as the `sobe/wp-theme` Composer dependency (Sage on
  Roots Acorn 6) and set as the default theme. Restored by `composer install`;
  not committed to this repo.

## Stack

- WordPress via Bedrock (Composer)
- PHP 8.4+
- Sobe Theme (Sage / Roots Acorn 6, Blade, Vite, Tailwind v4)
- WooCommerce-ready

## Requirements

- PHP **8.4+**
- Composer **2+**
- Node **22.12+** and npm (to build the theme's assets)
- MySQL / MariaDB
- A web server with its document root set to `web/`

## Getting started

```bash
git clone git@github.com:antoniaksander/sobe-bedrock.git
cd sobe-bedrock

composer install                  # WP core, Sobe Theme, and dependencies

cp .env.example .env              # then fill in DB creds, WP_HOME, and salts
# generate salts: https://roots.io/salts.html

# build the theme (it boots Acorn from its own vendor, then builds assets)
cd web/app/themes/sobe-theme
composer install
npm install
npm run build
```

Point the web server's document root at **`web/`**, browse to `WP_HOME`, run the
WordPress install, and activate **Sobe Theme**.

### Local (by WP Engine)

Create a site, set its **web root to `app/public/web`**, and put Local's DB creds
in `.env` (`DB_NAME=local`, `DB_USER=root`, `DB_PASSWORD=root`,
`DB_HOST=localhost`). Set `WP_HOME` to the site's Local domain.

## Structure

```
.
├── composer.json        # WP core + plugins + Sobe Theme as dependencies
├── config/
│   ├── application.php   # Bedrock config (constants, default theme)
│   └── environments/     # per-env overrides (development / staging / production)
├── web/
│   ├── app/              # wp-content: themes, plugins, mu-plugins, uploads
│   ├── wp/               # WordPress core (Composer-managed, gitignored)
│   ├── index.php
│   └── wp-config.php
└── .env                 # secrets + environment (gitignored)
```

## The theme

The Sobe Theme is a Composer dependency (`sobe/wp-theme`, tracked at `dev-main`)
installed to `web/app/themes/sobe-theme`. Update it with:

```bash
composer update sobe/wp-theme
```

For a client build, fork the theme and point this base at the fork — swap the
`repositories` VCS URL and the `sobe/wp-theme` constraint in `composer.json`.
See the theme's own
[client-fork guide](https://github.com/antoniaksander/sobe-theme/blob/main/docs/client-fork-guide.md).

## License

Licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE.md) — free to
use, modify, and share for non-commercial purposes with attribution; commercial
use requires written permission from Sobe Agency. Built on Roots Bedrock (MIT)
and other open-source dependencies, which retain their own licenses.

Copyright © Sobe Agency.
