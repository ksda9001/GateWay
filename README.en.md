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

## Add a category you can preview

In your own working copy, confirm that the `themes/webstack/` submodule is present. Append a menu entry to the existing `menu:` list in [_config.webstack.yml](_config.webstack.yml), then add a test card under a matching top-level YAML key (do not overwrite existing links or create a duplicate menu):

```yaml
menu:
  - name: Study resources
    icon: far fa-star
    config: myStudyLinks
myStudyLinks:
  - name: Example website
    url: https://example.com/
    img: /favicon.ico
    description: Local preview link
```

This is the minimal structure; merge it into the checked-in configuration. Run `npm run server` and open the address shown by Hexo (typically localhost:4000). Expect the new category and a clickable card. If it does not appear, check the config key, YAML indentation, selected WebStack theme and submodule. Clear generated cache if necessary with `npm run clean`, then regenerate. This workflow does not run deploy.

## Configuration and layout

| Path | Purpose |
| --- | --- |
| `_config.yml` | Global Hexo settings (currently WebStack theme) |
| `_config.webstack.yml` | Menus, grouped links, search, logos and theme settings |
| `themes/webstack/` | WebStack theme submodule |
| `source/`, `scaffolds/` | Content and templates |
| `public/` | Generated static pages |

Manage links and theme presentation in configuration rather than editing generated HTML. See [hexo-theme-webstack](https://github.com/HCLonely/hexo-theme-webstack) for upstream theme credit and configuration guidance. No root license file was found; the theme retains its own license. This is a site source/generated-file snapshot; no live deployment was attempted.

