# mcytd 应用库

本仓库由 `mcytd-store` 自动生成，作为应用商店的 GitHub 分片源，同时接受社区投稿。

- `apps/<uuid>/manifest.json` + `<apk_name>.1 … N`：应用分片（每片 0.5MB）
- `store/<pkg>/manifest.json` + `store-<版本>-<哈希8位>.apk.1 … N`：商店插件分片
- `apps.json`：应用库静态全量索引（API 不可达时客户端兜底）
- `icons/`：图标

## 如何投稿新应用

1. Fork 本仓库，把 **正经的 .apk / .bpk** 放到 `submissions/` 目录后提 PR：
   - 单文件超过 100MB 时分片上传：`xxx.apk.001`、`xxx.apk.002`…（按编号顺序拼接）；
   - 只允许改动 `submissions/`，改 `apps.json`、分片、图标等任何其他文件会被 CI 拒绝；
2. PR 由维护者**人工复核**：先用工具抓取审核（严格校验 APK 格式 + 静态风险分析
   给出 0-100 风险值），确认无问题后才会合并；
3. PR 合并进 main 后，服务器自动：下载 → 校验格式 → 切 0.5MB 分片 → 算 SHA-256 →
   写入应用库并更新 `apps.json`（manifest 里记录**上传者**与**风险值**；
   已存在的应用不会被修改或重复添加）。

raw 访问格式：
`https://raw.githubusercontent.com/<owner>/mcytd-app-library/main/apps/<uuid>/<chunk>`
