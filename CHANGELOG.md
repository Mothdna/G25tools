# Changelog

## v1.52.39 · GitHub Pages 包（AtomGit 直连版）

- **取消同源 `assets/` 优先逻辑**：GitHub 版 `index.html` 现在与独立单文件版一致，直接按需请求 AtomGit API 上的 7 个外置资源；不再产生 `assets/...` 404，也不再回退。
- **本包不再包含 `assets/` 目录**：仓库只需 `index.html`（及可选的 `.nojekyll`）；旧 `assets/` 可保留或删除，页面不会访问。
- `index.html` 大小 **636,926 B**，gzip -9 **191,770 B**，MD5 `83650347be2b0ee46c7e53581232365a`；与 `G25Tools_v1.52.39.html` 逐字节一致。
- 功能与算法口径不变：瘦身版外置资源、按需加载、Float64 无损通用模型 SimV6（`968` 中心 / `Ntrain=5951`）、坐标前缀 `SimV6_`；内存缓存 → Cache Storage → AtomGit API，长度 + SHA-256 校验。
- 本地 Chromium 移动端回归：7 个 AtomGit 资源全部成功加载、0 个 `assets/` 请求、无页面错误、无横向溢出。
