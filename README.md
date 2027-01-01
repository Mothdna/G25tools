# G25Tools

**G25Tools v1.52.31** · 基于 G25（Global25）25 维坐标的单文件纯前端分析与转换工具。

- 入口文件：`index.html`（自包含 HTML，实测大小 **1,454,119 B ≈ 1.39 MB**）
- 坐标算法前缀：**`SimV5_`**（基因型转码导出的坐标行首列直接携带算法版本标识）
- 界面语言：中文 / English（支持界面内切换与跟随浏览器语言）
- 精度口径：个人芯片原生精修模型内嵌（425 个 25 维支持向量 + 425 对偶权重 + 25 维均值残差，Float64 无损打包）；个人域直接精修、无需等待外置先验；域外模拟先验模型**固定从 Gitee 拉取明文全量包 `GT_SIM_MODEL.json`**（1,394,135 B，SHA-1 + SHA-256 双重校验），与原始模型 **逐位一致（`maxdiff = 0`）**
- 隐私边界：基因型文件解析、转码计算、距离/拟合/PCA/聚类全部在浏览器本地完成，个人基因型文件不上传服务器

## 功能板块

1. **距离 / 拟合（Distance / Single / Multi）**
   - `Distance`：目标与各参照对象的 25 维欧氏距离（Vahaduo 口径原始 25 维距离，不除以 500），按距离升序输出。
   - `Single` / `Multi`：单源/多源蒙特卡洛拟合（`prepareTarget` / `prepareSource` 500 slots 与 `fastMonteCarlo` 流程）。
   - 素材池：内置参考集（2689 个现代人群坐标）与用户坐标批次混合管理；批次胶囊紧凑流式并排（窄屏自动紧凑换行、5px 等距），添加与移除有顺流撑开/收拢动效与状态反馈，支持单批删除、一键清空与恢复内置集。按钮悬停/点击反馈结束后自动复位，触屏不粘滞高亮；超长样本名/文件名在胶囊、候选、结果表、图表说明等处完整折行显示且不溢出屏幕。
2. **PCA**：2D PCA、3D PCA 与 Custom PCA，基于内嵌 `ml@4.0.0` 矩阵/SVD 引擎。
3. **热力图**：按 25 维欧氏距离在地图上着色并列出遗传距离最近的人群；陆地轮廓已内嵌。
4. **模拟坐标（G25 坐标生成器）**
   - 原始基因文件本地转码：基于 openG25 1.0.0 转码机制，自动识别芯片类型与覆盖度。
   - **个人芯片原生精修（v1.52.31）**：openG25 投影引擎对未知芯片（profile=17）且核心匹配 ≥120,000 时启用 dense 扩展（`extension.gaps` + `field` + `refineDense` 致密残差校正）；在此基础上使用内嵌的 17 人纯 rsID 投影残差模型（25 维均值残差 + RBF KRR，固定 `grel=0.2`、`alpha=3.0`）。17 人严格留一（LOO）平均 L2 距离由原版 0.0068735 降至 **0.0054250（−21.1%）**，较 v1.52.30 报告的 0.0055596 再降约 2.4%；原始（未精修）投影平均误差 0.0068735 → 0.0065716（17/17 改善）。个人域直接完成精修，不再等待 `GT_SIM_MODEL` 下载；偏离个人域的目标仍按需加载外置模拟先验，低覆盖 HO 芯片（核心位点约 7.0–8.8 万）按需加载 HO 模型，各类模型不跨域叠加。
   - 人群加权混合合成 / 成分百分比转换为 G25 坐标，结果可一键送入距离拟合、热力图或素材池。
   - **chr:pos 全位点匹配（v1.52.29 起统一默认，无开关）**：所有芯片文本（TXT/CSV/TSV）均先取前 600 行有效位点用内置 hg19/GRCh37 位点表校验坐标；通过则按 `chr:pos` 匹配 openG25 全量 678,540 位点（补回 23 魔方 `mf…` 等缺失 rsID 的行），不依赖 txt 头部是否声明 build；疑似 hg38/GRCh38 或证据不足时自动回退纯 rsID 匹配并在结果卡注明。VCF 保持原有归一化流程。个人精修基准投影仍统一为纯 rsID 投影，并在未知个人芯片核心匹配 ≥120,000 时启用 openG25 dense 扩展（与 17 人训练及严格 LOO 口径一致）。
   - 导出的主 G25 坐标首列直接写为 `SimV5_` 前缀（无单独「算法版本」输入框），支持切换查看原版坐标。四个子模式（基因型转码 / 人群混合模拟 / 坐标平均 / 计算器成分转 G25）均支持中途打断连续切换，只保留目标面板。
5. **聚类树（Dendrogram）**：G25 欧氏距离层次聚类（UPGMA / WPGMA / 单连接 / 全连接），反映遗传相似性，非家系树。

## 部署到 GitHub Pages

本包为仓库根目录直铺结构：`index.html` 与 `.nojekyll` 位于仓库根目录，无需构建步骤。

1. 在 GitHub 新建公开仓库（例如 `G25Tools`）。
2. 将本压缩包**解压后的全部文件（含 `.nojekyll`、`.gitignore` 等隐藏文件）**传到仓库根目录：
   - 网页上传：仓库页 → **Add file → Upload files** → 拖入文件并 Commit changes；
   - 或用 git：
     ```bash
     git init
     git add .
     git commit -m "Release G25Tools v1.52.31"
     git branch -M main
     git remote add origin https://github.com/<你的用户名>/<仓库名>.git
     git push -u origin main
     ```
3. 仓库 **Settings → Pages → Build and deployment**：Source 选 **Deploy from a branch**，Branch 选 **`main` / `/ (root)`** → Save。
4. 约 1 分钟后访问 `https://<你的用户名>.github.io/<仓库名>/`。

> 注意：不要用 GitHub 网页在线编辑器粘贴 1.39 MB 的 HTML 源码（长文本易截断），请使用 **Upload files** 或 `git push`。
> GitHub Pages 部署后的首次打开需联网从 Gitee 同步内置坐标集与模拟先验模型，成功后写入浏览器缓存。

## 数据与联网边界说明

| 数据 / 功能 | 来源 | 首次是否需联网 | 缓存机制 |
|---|---|---|---|
| 内置 G25 坐标集（首屏同步门控） | Gitee `mothdna/g25-coordinate-set` | 首次打开需联网同步 | 浏览器 Cache Storage（`openg25-builtin-coords-v2-moriopoulos2026`） |
| **模拟先验全量模型 `GT_SIM_MODEL.json`** | Gitee `mothdna/openg25-weight-file` 根目录 `GT_SIM_MODEL.json`（固定只拉明文 `.json`，不拉 `.gz`） | 页面启动约 1.8s 后自动预加载（或首次计算触发；个人域内嵌精修不依赖该下载） | 浏览器 Cache Storage（`g25tools-sim-model-v1`），二次打开命中缓存后免下载 |
| openG25 转码投影权重（约 158.8 MB） | Gitee `mothdna/openg25-weight-file` 分卷 / `fj-blanco/openG25` 镜像 | 首次使用原始基因文件转码时下载 | 浏览器 Cache Storage + 分块 SHA-256 校验 |
| 个人芯片原生精修模型（425 个 25 维支持向量 + 425 对偶权重 + 均值残差） | 已内嵌在 `index.html` | **零额外下载**（个人域不等待外置先验） | 无需缓存 |
| HO 低覆盖校准模型 | Gitee `mothdna/openg25-weight-file/ho_cal_v2.json.gz` | 仅在遇到低覆盖 HO 芯片时下载 | 浏览器 Cache Storage（`g25tools-ho-cal-v1`） |

模拟先验模型加载细节：
- **固定明文全量包**：只请求 `GT_SIM_MODEL.json`（大小 1,394,135 B，Git Blob SHA-1 `f8f8868cbdd3046e8db22b2b96207ed8ebe109db`，SHA-256 `e527919be21a6dcec06aa7f701e4b3d39444618fd38b76a2cdbb8c6ee01e1939`）。网络回退仅限 Gitee 不同 API 线路（`git/blobs` → `contents` → `api.gitee.com`），**不会改拉任何 `.gz` 压缩包**。Gitee 上的 `GT_SIM_MODEL.json.gz` 是否保留均不影响本工具。
- **作用域与就绪保护**：命中个人域（内嵌模型保护圈内）的样本直接使用内嵌精修，不等待 `GT_SIM_MODEL`；仅域外模拟先验路径在模型未就绪时保持原版坐标并提示「先验模型加载中」，就绪后自动重算；若网络失败显示「重试」入口，点击状态行或重跑样本即可重试。

## 模型与版本口径说明（如实披露）

- 本版 `index.html` 体积为 **1,454,119 B（1.39 MB）**，继续使用无损 Float64 模型打包，不使用 Float32 近似权重；外置 `GT_SIM_MODEL.json` 内容与校验值未改动。
- 软件版本号采用 `v1.52.31`，坐标算法前缀升为 **`SimV5_`**。个人精修数值变化已如实记录：官方原版投影 17 人平均 L2 0.0068735 → 新精修严格 LOO 0.0054250（−21.1%）；样本内拟合均值 0.0049032 仅作拟合参考，不作为泛化指标。严格 LOO 每一折仅用其余 16 人重估均值残差与 KRR 对偶权重；超参 `grel=0.2`、`alpha=3` 固定，未逐折调参。页面仅内嵌模型参数（投影坐标支持向量、对偶权重和均值残差），不存储、不查表任何样本的原生 G25 坐标。
- **坐标首列命名简洁去重**：自动转码样本原名以 `Sim_` 或旧版 `SimV3_` / `SimV4_` 开头时（如 `Sim_莫父`、`SimV4_莫父`），导出首列直接替换为 `SimV5_`（显示为 `SimV5_莫父`），不再叠前缀；已带 `SimV5_` 的行保持不变；其他名称前置补 `SimV5_`。卡片标题、内部样本名与原版对照行不受影响；BOM 与 `label@` / `labelonly@` 引导头保留。
- 模拟先验与个人精修训练口径：外置 `GT_SIM_MODEL.json` 继续由纯 AADR 594 现代个体 × 3 种芯片掩膜共 1,782 个模拟样本训练，不使用个人原生标签；个人芯片精修模型仅使用用户提供的 17 个个人芯片样本。17 人严格 LOO 属于同队列交叉验证（模型结构/超参未逐折调优，但不能替代完全独立外部队列盲测）；AADR 320 行跨族群掩膜验证中，强制 dense 使原始投影误差下降 0.51%（171/320 改善），支持该引擎改动并非仅对 17 人过拟合。
- 完整性校验：`md5sum -c MD5SUMS`（当前 `index.html` MD5：见 `MD5SUMS`）。

## CHANGELOG

详见 [`CHANGELOG.md`](./CHANGELOG.md)。

## 数据来源与致谢

- **openG25**（<https://github.com/fj-blanco/openG25>）：原始基因型到 G25 25 维坐标的开源转码机制。
- **G25（Global25）坐标体系**：25 维遗传坐标投影框架；内置人群坐标集托管于 Gitee `mothdna/g25-coordinate-set`。
- **Vahaduo / custompca**（<https://github.com/vahaduo/custompca>）：距离与蒙特卡洛拟合口径、PCA 数值引擎来源参考。
- **ml@4.0.0**、**fflate 0.8.2**：内嵌数值计算与解压库（均 MIT License）。

## 免责声明

本工具输出的遗传距离、祖源拟合比例、坐标模拟与聚类结果仅供群体遗传学探索与个人参考，不构成医学诊断、法医学结论或家系血缘证明。

## License

MIT License（详见 [`LICENSE`](./LICENSE)；内嵌第三方组件 `ml@4.0.0` 与 `fflate` 同为 MIT License）。
