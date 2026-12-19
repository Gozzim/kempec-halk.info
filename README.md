# kempec-halk.info — Portfolio Website

Personal portfolio website of **Kempec Halk**, built with [Hugo](https://gohugo.io/) and the [hugo-profile](https://github.com/gurusabarish/hugo-profile) theme (multilingual: English & German, with automatic system-language detection and English fallback).

## Setup

Clone the repository including the `hugo-profile` theme submodule:

```bash
git clone --recurse-submodules git@github.com:Gozzim/kempec-halk.info.git
cd kempec-halk.info
```

If already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

## Local Development

Requires **Hugo `v0.124.0` or newer**.

```bash
hugo server
```

## Production Build

```bash
hugo --cleanDestinationDir
```

The static site is generated in `./public/` (English at `/`, German at `/de/`).

## Updating the Theme

All site-specific customizations live in top-level `layouts/`, `i18n/`, and `static/style.css`, keeping `themes/hugo-profile` clean. To pull upstream theme updates:

```bash
git -C themes/hugo-profile pull origin master
```
