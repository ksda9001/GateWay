# GateWay — Hexo navigation site

[中文](./README.md) · **English**

## Overview

A static web-directory project built on Hexo 7.3.0 and the WebStack theme. YAML configuration controls navigation menus, groups, search and site styling; Hexo renders static pages for hosting.

## Local preview

With a compatible Node.js and npm environment:

```bash
git clone --recurse-submodules https://github.com/ksda9001/GateWay.git
cd GateWay
npm ci
npm run server
```

For an existing non-recursive checkout, run `git submodule update --init --recursive` to retrieve the theme. Use `npm run build` to generate `public/` and `npm run clean` to clear generated cache.

## Configuration and layout

| Path | Purpose |
| --- | --- |
| `_config.yml` | Global Hexo settings (currently WebStack theme) |
| `_config.webstack.yml` | Menus, grouped links, search, logos and theme settings |
| `themes/webstack/` | WebStack theme submodule |
| `source/`, `scaffolds/` | Content and templates |
| `public/` | Generated static pages |

Manage links and theme presentation in configuration rather than editing generated HTML. See [hexo-theme-webstack](https://github.com/HCLonely/hexo-theme-webstack) for upstream theme credit and configuration guidance. No root license file was found; the theme retains its own license. This is a site source/generated-file snapshot; no live deployment was attempted.
