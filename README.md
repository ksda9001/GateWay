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

## 为导航站添加一个真实可预览的分类

在自己的工作副本中，先检查 `themes/webstack/` 子模块已检出。然后在 [_config.webstack.yml](_config.webstack.yml) 的原 `menu:` 列表中追加一项，并在独立同级 YAML 键下增加测试卡片（不要覆盖已有链接或创建重复 menu）：

```yaml
menu:
  - name: 学习资源
    icon: far fa-star
    config: myStudyLinks
myStudyLinks:
  - name: 示例网站
    url: https://example.com/
    img: /favicon.ico
    description: 本地预览用链接
```

上例为最小结构，实际编辑时需与现有配置合并。运行 `npm run server` 后打开 Hexo 输出的本地地址（通常为 localhost:4000），预期在导航站出现新分组及卡片，点击可前往示例网站。若页面不更新，检查 `config` 名称与键匹配、YAML 缩进、已启用 WebStack 主题；必要时 `npm run clean` 后重新构建。这个流程不调用 deploy。

## 配置和目录

| 路径 | 说明 |
| --- | --- |
| `_config.yml` | Hexo 全局配置（当前主题为 webstack） |
| `_config.webstack.yml` | 菜单、分组链接、搜索、Logo 和主题设置 |
| `themes/webstack/` | WebStack 主题子模块 |
| `source/`、`scaffolds/` | 内容与模板 |
| `public/` | 生成的静态页面 |

网站链接和主题显示优先通过配置管理，避免直接修改生成页面。主题来源与具体配置说明见 [hexo-theme-webstack](https://github.com/HCLonely/hexo-theme-webstack)。本仓库未发现根级许可证文件；主题沿用其自身许可证。当前是站点源码/生成文件快照，本次没有启动真实部署。

