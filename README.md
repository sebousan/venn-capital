# Venn Capital

Website of [Venn Capital](https://www.venn-capital.com), built with [Hugolify](https://www.hugolify.io) v2 and [hugolify-theme-bootstrap](https://github.com/Hugolify/hugolify-theme-bootstrap).

## Host

<https://venn-capital.netlify.app>

[![Netlify Status](https://api.netlify.com/api/v1/badges/2ce54a03-ebd4-47e5-8bee-ab5a937b5092/deploy-status)](https://app.netlify.com/sites/venn-capital/deploys)

## Requirements

- [Hugo extended](https://gohugo.io/installation/) >= 0.158.0 (0.172.0 on Netlify)
- [Dart Sass](https://sass-lang.com/dart-sass/) (installed by the Netlify build)
- [Go](https://go.dev/doc/install)
- Node.js >= 24.5 (22.20 on Node 22) with yarn

## Installation

Clone

```bash
git clone git@github.com:sebousan/venn-capital.git
```

Install

```bash
yarn install:hugolify && yarn install
```

`install:hugolify` runs `hugo mod get` then `hugo mod npm pack`, which collects the npm dependencies of the Hugo modules into the `packages/hugoautogen` workspace. Run it again after adding, removing or updating a module.

Launch

```bash
yarn watch
```

## What the site adds to hugolify-theme-bootstrap

- `assets/sass/`: the look of the site (Inter, colours, header, footer, blocks), kept as it was with Hugolify v1
- `layouts/_partials/`: the header and its menu modal, the footer, the hero, the carousel, information, pushes, quote and selected persons blocks, the persons and publications pages, and the authors of the blog (`publications_authors`, a taxonomy of the site, also in the filters)
- `layouts/_partials/admin/`: the fields and blocks of the CMS that the site adds (carousel, information, the statute of a person, the author of a publication)

## CMS

Decap CMS at `/admin/`, editors sign in with Netlify Identity (Git Gateway). Images go to `assets/images/uploads`, PDF to `static/pdf`.

## Documentation

<https://www.hugolify.io/docs/>
