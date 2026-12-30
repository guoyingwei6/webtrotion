# webtrotion

基于 [Webtrotion](https://github.com/nerdymomocat-templates/webtrotion-astro-notion-cms-website-blog)（`v2.5.3` / Astro 7）搭建的 Notion 驱动静态站点，部署于 GitHub Pages：

- 线上地址：<https://guoyingwei6.github.io/webtrotion/>
- 上游仓库：`nerdymomocat-templates/webtrotion-astro-notion-cms-website-blog`

## 配置说明

- 站点配置：[`constants-config.json5`](./constants-config.json5)（Notion `database-id`、作者信息、社交链接、统计与评论配置等）。
- 构建密钥：在 GitHub 仓库 Secrets 中配置 `NOTION_API_SECRET`（如需清理旧缓存，可额外配置 `DELETE_CACHES_GH_TOKEN`）。

## 本地检查

需要 Node.js `>=26.3.0`：

```bash
npm ci --ignore-scripts
npm run check
```

> 说明：`astro build` 需要有效的 `NOTION_API_SECRET` 环境变量才能拉取 Notion 数据。

## 部署触发

通过 [`.github/workflows/astro.yml`](./.github/workflows/astro.yml) 部署至 GitHub Pages：

- 推送到 `main` 分支时自动构建部署；
- 支持在 GitHub Actions 页面手动触发 `workflow_dispatch`；
- 定时任务每周一 `03:17 UTC`（`17 3 * * 1`）检查并同步构建一次。
