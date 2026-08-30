# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The Jekyll source for https://selenide.org (project site for the Selenide Java testing library). This repo's default/main branch is `gh-pages`, and GitHub Pages builds and serves it directly — there is no separate CI build/deploy pipeline.

## Commands

Serve the site locally with Jekyll (Ruby/Bundler required):

```sh
./start.sh
# equivalent to:
bundle exec jekyll serve --future --incremental --safe --strict_front_matter --limit_posts 15000 --open-url --port=4003
```

First-time setup: `bundle install`.

Dev-mode variants (baseurl `""` instead of `/selenide-site-ng/`, useful when testing locally), documented as comments in `_config_dev.yml`:

```sh
bundle exec jekyll serve --config _config.yml,_config_dev.yml --livereload
bundle exec jekyll serve --config _config.yml,_config_dev.yml --drafts --livereload
```

There is no test suite and no linter configured for this repo.

### Node/Gulp asset tooling (`util_node_js/`)

A secondary, largely legacy Gulp setup lives in `util_node_js/` (separate `package.json`, excluded from Jekyll processing via `_config.yml`'s `exclude`). It provides SVG sprite generation and a browser-sync dev server:

```sh
cd util_node_js && npm install
npx gulp            # default task: builds the SVG sprite (server task is commented out)
npx gulp sprite:svg
npx gulp server      # browser-sync over the built _site
```

## Localization architecture

The site is bilingual (English/Russian) via a **hand-rolled scheme, not a plugin** — `jekyll-polyglot` is explicitly commented out in `_config.yml`. Understanding this is necessary before touching any page or layout:

- Content pages live in per-language directories: `en/*.en.{html,md}` and `ru/*.ru.{html,md}`.
- Each page's front matter sets `lang: en` / `lang: ru`, an explicit `permalink: /en/...` or `/ru/...`, and a `menu_order` used to sort nav items (default `menu_order: 100`, set in `_config.yml`'s `defaults`).
- `site.languages: ["en", "ru"]` and `site.default_lang: "en"` in `_config.yml` drive the language switcher in `_includes/header.html`, which builds links by string-replacing the current language prefix in `page.url`.
- `_layouts/default.html` sets `<html lang="{{ page.lang | default: site.lang | default: "en" }}">`.
- `_includes/header.html` builds the nav menu from `site.pages | sort: "menu_order"`, filtering to pages whose `lang` matches `page.lang` and that aren't flagged `exclude_from_nav: true`.
- Because there's no polyglot plugin, EN and RU content must be kept in sync manually page-by-page — when editing copy on one language's page, check whether the other language's equivalent page needs the same change (see commit history: "start syncing EN and RU texts").
- `js`, `img`, `css` are listed in `exclude_from_localization` (currently unused by any plugin, but signals intent that these are shared, non-localized assets).

## Layout/include structure

- `_layouts/default.html` is the base layout: includes `favicons.html`, `head.html`, `header.html`, renders `{{ content }}`, then `footer.html`, then loads vendor JS (jQuery, particles.js, scrollreveal, slick) followed by `js/script.js`.
- `_layouts/page.html` and `_layouts/home.html` build on top of `default` for simpler content pages vs. the homepage.
- `_includes/lib/` holds smaller reusable snippets (e.g. SVG icon helper).
- Styles are Sass under `_sass/`, aggregated through `css/main.scss` (Jekyll's built-in Sass processing — no separate Sass build step needed for the site itself).
- Static assets: `img/` (photos/illustrations), `svg-icons/` (raw icons, source for the Gulp-built sprite in `img/sprite.svg`), `logo/` (brand assets, excluded from Jekyll processing).

## Front matter conventions

- `layout`: `default`, `page`, `home`, or `post`.
- `permalink`: always set explicitly for localized pages (e.g. `/en/quick-start/`).
- `lang`: `en` or `ru` — required for nav/lang-switch logic to work correctly.
- `menu_order`: integer controlling nav ordering; omit only for pages that shouldn't appear in the main nav (pair with `exclude_from_nav: true`).
