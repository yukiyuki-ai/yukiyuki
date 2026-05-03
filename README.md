# yukiyuki.ai

Yuki Liu 的个人静态网站仓库。

当前根目录首页 `index.html` 是 `yukiyuki.ai` 的主首页：一个单页、双语、可直接上线的 personal editorial homepage / living profile / under-construction creative lab。

## 目录结构

- `index.html`：站点首页，也就是 `yukiyuki.ai` 的首页本体。
- `GTM`：GTM 咨询项目模板页，对应 `yukiyuki.ai/GTM`。
- `competitiveresearch.html`：Competitive Research 方法架构页，部署为 `yukiyuki.ai/competitiveresearch`。
- `founderip.html`：Founder IP 模块首页，对应 `yukiyuki.ai/founderip`。
- `founderip/`：Founder IP 独立二级模块内容页。
  - `founderip/a16zguide.html`：公开页《a16z 创始人 IP 打法地图与方法论总结》，对应 `yukiyuki.ai/founderip/a16zguide`。
- `sharing/`：独立分享页与素材，适合演讲、notes、活动后内容等单文件页面。
  - `sharing/0424aimoneychain.html`：公开分享页《当 AI 开始用钱》。
  - `sharing/0424aimoneychain.md`：该分享页的结构说明。
  - `sharing/yuki-wechat-qr-0415.jpg` / `.png`：相关素材。
- `.github/workflows/deploy-prod.yml`：推送 `main` 后自动部署静态站点内容。

## 本地预览

这是一个零依赖静态站，直接打开即可：

```bash
open index.html
```

如果需要通过 `http://` 预览：

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000/`。

## 部署

推送到 `main` 会触发 GitHub Actions，把静态站资源同步到 Azure Blob Storage 的 `$web` 容器。

## 后续扩展建议

- 首页继续在 `index.html` 上迭代，适合保持轻量和快速上线。
- 新增 Founder IP 相关内容时，放到 `founderip/` 下，保持为独立二级模块。
- 演讲、活动 notes、一次性分享材料放到 `sharing/` 下。
- 如果后面要扩展为多页站，可以保留当前首页作为 root landing page，再增加 `writing/`、`talks/`、`friends/` 等目录。
