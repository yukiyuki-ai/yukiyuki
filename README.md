# yukiyuki

Yuki Liu 的个人静态分享站点，用来托管对外演讲 / 分享用的单文件 HTML。

## 目录结构

- `index.html`：站点首页，列出当前可访问的页面路径。
- `sharing/`：对外分享的具体页面与素材，每个分享文件用同名前缀自成一组。
  - `sharing/0424aimoneychain.html`：《当 AI 开始用钱》演示文稿（单文件 HTML，内联 CSS/JS）。
  - `sharing/0424aimoneychain.md`：该演示的结构说明与替换指引。
  - `sharing/yuki-wechat-qr-0415.jpg` / `.png`：演示第 2 页使用的公众号二维码。
- `.github/workflows/deploy-prod.yml`：main 分支推送后自动部署到 Azure Blob Storage 静态站点 `$web` 容器。

## 本地预览

所有页面都是零依赖静态文件，直接用浏览器打开即可：

```bash
open index.html
# 或者
open sharing/0424aimoneychain.html
```

如果需要通过 http:// 访问（某些浏览器对 `file://` 的相对路径更严格）：

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000/`。

## 部署

推送到 `main` 会触发 `deploy-prod.yml`：把仓库里的 HTML / CSS / JS / 图片 / 字体等静态资源同步到 Azure Blob Storage 的 `$web` 容器。Markdown、日志、jsonl 等非站点资源不会被上传（由 workflow 里的 include/exclude 规则控制）。

## 新增一个分享页

1. 在 `sharing/` 下新增 HTML（建议文件名带日期前缀，例如 `0424xxx.html`），相关素材和说明文件用相同前缀区分。
2. 把链接加到根目录 `index.html` 的列表里。
3. 推送 `main`，等待 GitHub Actions 跑完即可。
