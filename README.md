# GateWay — Hexo 导航站工程

**中文** · [English](README.en.md)

## 简介

基于 Hexo 7.3.0 和 WebStack 主题构建的静态网址导航站工程。通过 YAML 设置导航菜单、分组、搜索和站点样式，生成可由静态服务器发布的页面。

## 本地预览

确保已安装兼容的 Node.js 与 npm：

```bash
git clone --recurse-submodules https://github.com/ksda9001/GateWay.git
cd GateWay
npm ci
npm run server
```

若已有普通克隆，运行 `git submodule update --init --recursive` 检出主题。使用 `npm run build` 生成 `public/`，`npm run clean` 清理生成缓存。

## 配置和目录

| 路径 | 说明 |
| --- | --- |
| `_config.yml` | Hexo 全局配置（当前主题为 webstack） |
| `_config.webstack.yml` | 菜单、分组链接、搜索、Logo 和主题设置 |
| `themes/webstack/` | WebStack 主题子模块 |
| `source/`、`scaffolds/` | 内容与模板 |
| `public/` | 生成的静态页面 |

网站链接和主题显示优先通过配置管理，避免直接修改生成页面。主题来源与具体配置说明见 [hexo-theme-webstack](https://github.com/HCLonely/hexo-theme-webstack)。本仓库未发现根级许可证文件；主题沿用其自身许可证。当前是站点源码/生成文件快照，本次没有启动真实部署。
