# Agent Instructions

本仓库是一个静态站点，通过 GitHub Actions 部署到 Azure Blob Storage，前面挂 Cloudflare。

## 部署机制（重要）

- 部署 workflow 文件 `.github/workflows/azure-static-web-apps-*.yml` **已经固定，不要修改**。
- 部署逻辑只有两步：rsync 按扩展名白名单暂存文件 → `az storage blob upload-batch` 一次性上传。
- 无扩展名的友好 URL（如 `/competitiveresearch` 对应 `competitiveresearch.html`）由 **Cloudflare rewrite 规则**处理，**不要**在 workflow 里添加任何"上传无扩展名版本"的逻辑。
- 不要在 workflow 里为单个文件添加 `az storage blob upload` 步骤。所有文件都由 `upload-batch` 统一处理。
- 不要往 workflow 里加 stale blob 清理逻辑。已下线文件的清理是一次性手动操作，不应进入 CI。

## 新增内容时

- **新增页面或资源**：直接放到对应路径，扩展名在白名单内（html/css/js/mjs/图片/字体/pdf/xlsx 等）即可，无需改 workflow。
- **需要新的资源类型**（白名单里没有的扩展名）：在 workflow 的 rsync `--include` 列表里加一行，仅此而已。
- **新增友好 URL**：在 Cloudflare 配置 rewrite 规则，不要动 workflow。

## 修改 workflow 的红线

如果你（agent）认为 `.github/workflows/` 下的部署脚本需要修改，**先停下来询问用户**，说明你想改什么、为什么。不要自行修改。

## 其他

- 提交信息用简短的中文或英文均可，单行即可，不需要 conventional commits 前缀。
- 不要主动创建 README、CHANGELOG 等文档文件，除非用户明确要求。
