# G25Tools

**G25Tools v1.52.39 · GitHub Pages / 静态托管包（AtomGit 直连版）**

- 入口文件：`index.html`（**636,926 B**，gzip -9 约 **191,770 B**，MD5 `83650347be2b0ee46c7e53581232365a`）
- 外置资源：**不在本包内**，按需直接从 AtomGit 仓库 `gcw_IfUjeSK8/G25Tools` 的公开 API 读取
- 坐标算法前缀：**`SimV6_`**
- 界面语言：中文 / English
- 精度口径：单一通用原生精修模型 `SimV6-universal-1.0`（Float64 无损、968 个 RBF 中心、50,147 个参数），不依赖芯片型号白名单或域门控；关闭开关后输出原版 openG25 坐标
- 本版本与独立单文件版 `G25Tools_v1.52.39.html` 的 `index.html` **逐字节一致**（MD5 `83650347be2b0ee46c7e53581232365a`）

## 本包内容

- `index.html`：页面入口（直接走 AtomGit 资源，无需同源 `assets/`）
- `README.md`、`CHANGELOG.md`、`LICENSE`、`.nojekyll`、`.gitignore`、`MD5SUMS`
- **不再包含 `assets/` 文件夹**；仓库里旧的 `assets/` 可以保留不动或删除，页面不会请求它

## 外置资源加载与缓存

首屏不请求任何外置资源；只有首次使用对应功能时，才通过 AtomGit API 按需加载：

`https://api.atomgit.com/api/v5/repos/gcw_IfUjeSK8/G25Tools/contents/<文件名>?ref=main`

加载顺序：内存缓存 → Cache Storage（键 `g25tools-ext-v152390`）→ AtomGit API；每个资源都做长度 + SHA-256 校验（`crypto.subtle` 可用时），校验通过才写入缓存。**不会请求同源 `assets/`，因此首次使用功能不会出现 404 回退。**

| 外置资源（AtomGit） | 大小 | 加载/使用时机 |
|---|---:|---|
| `G25Tools_simv6_universal.f64.gz` | 383,494 B | 首次开启或运行“通用原生精修” |
| `G25Tools_pca_ml.min.js` | 196,908 B | 首次运行 2D/3D/Custom PCA |
| `G25Tools_geo.json.gz` | 333,350 B | 首次生成热力图 |
| `G25Tools_gt_worker.js` | 50,176 B | 首次运行基因型转码 |
| `G25Tools_gt.wasm` | 21,944 B | 首次运行基因型转码 |
| `G25Tools_dendrogram.js` | 30,371 B | 首次切换到聚类树板块 |
| `G25Tools_kc_matrices.json.gz` | 58,639 B | 首次运行 K36/K47 等计算器转 G25 |

> 首屏内置 G25 坐标集仍需联网从 Gitee `mothdna/g25-coordinate-set` 同步并写入浏览器缓存；首次使用原始基因文件转码时还会从 Gitee 拉取 openG25 投影权重分卷。本包不是完整离线包；基因型解析、转码、精修与所有分析均在浏览器本地完成，不上传个人基因型文件。

## 部署到 GitHub Pages

本包为仓库根目录直铺结构：解压后把 `index.html`、`.nojekyll` 等放在仓库根目录（与旧 `index.html` 同级）即可，无需构建步骤。

1. 打开 GitHub 仓库（如 `mothdna/G25tools`）→ **Add file → Upload files**。
2. 上传新的 `index.html` 覆盖仓库根目录旧文件（也可连同 `.nojekyll` 一起上传）并提交。
3. 仓库 **Settings → Pages**：Source 选 **Deploy from a branch**，Branch 选当前发布分支（通常 `main`）的 **`/ (root)`** → Save。
4. 等 1–3 分钟部署完成后访问 `https://<用户名>.github.io/<仓库名>/`。

- 不需要再上传 `assets/` 文件夹。
- 如果仓库里已有旧 `assets/`，不删除也没关系；新版 `index.html` 不会读取它。
- 不要用 GitHub 网页在线编辑器直接粘贴整份 HTML（易截断），请用 **Upload files** 或 `git push` 替换文件。

## 回归验证

- Chromium 390×844 移动端视口本地回归：7 个资源全部由 AtomGit 请求返回 200；`assets/` 请求数 **0**；模型 `M=968 / Ntrain=5951`、PCA 引擎、49 个 KC 矩阵、陆地轮廓（4,783 环）、转码 Worker/WASM、聚类树全部加载成功；无页面错误、无横向溢出。
- 与独立单文件版 v1.52.39 逐字节一致，算法/数值口径不变。

## 数据来源与致谢

- **openG25**：<https://github.com/fj-blanco/openG25>
- **G25（Global25）坐标体系**：内置人群坐标集托管于 Gitee `mothdna/g25-coordinate-set`
- **Vahaduo / custompca**：距离、蒙特卡洛拟合与 PCA 数值参考
- **ml@4.0.0**、**fflate 0.8.2**：MIT License（`ml@4.0.0` 外置于 AtomGit；`fflate` 内联在 `index.html`）

## 免责声明

本工具输出的遗传距离、祖源拟合比例、坐标模拟与聚类结果仅供群体遗传学探索与个人参考，不构成医学诊断、法医学结论或家系血缘证明。

## License

MIT License（详见 [`LICENSE`](./LICENSE)）。
