# G25Tools

**G25Tools v1.52.39** · 基于 G25（Global25）25 维坐标的纯前端分析与转换工具（按需加载外置资源的瘦身版）。

- 入口文件：`index.html`（GitHub 包内版本大小 **637,983 B ≈ 0.61 MB**；与独立单文件版 v1.52.39 功能与算法同口径，仅增加 GitHub Pages 同源 `assets/` 优先读取与 AtomGit 回退）
- 外置资源：`assets/` 下 7 个文件，合计 **1,074,882 B ≈ 1.03 MB**
- 坐标算法前缀：**`SimV6_`**（基因型转码导出的坐标行首列直接携带算法版本标识）
- 界面语言：中文 / English（支持界面内切换与跟随浏览器语言）
- 精度口径：**单一通用原生精修模型**（`SimV6-universal-1.0`，线性 Ridge + RBF-KRR 双分支等权混合，968 个 RBF 中心、50,147 个 Float64 参数；模型以 Float64 原始字节 gzip 外置在 `assets/G25Tools_simv6_universal.f64.gz`，按需加载，**不使用 Float32 近似**）；所有现代/古代、HO 低覆盖、模拟掩膜、个人芯片及未见过的新芯片类型统一走同一公式，不依赖 `profile=17`、芯片型号白名单或域门控；关闭开关后输出原版 openG25 坐标
- 隐私边界：基因型文件解析、转码计算、距离/拟合/PCA/聚类全部在浏览器本地完成，个人基因型文件不上传服务器

## 包结构

- `index.html`：页面入口（瘦身版，不内嵌大块资源）
- `assets/`：7 个按需加载的外置资源
- `README.md` / `CHANGELOG.md` / `LICENSE` / `.nojekyll` / `.gitignore` / `MD5SUMS`

| 外置资源 | 大小 | 加载/使用时机 |
|---|---:|---|
| `assets/G25Tools_geo.json.gz` | 333,350 B | 首次生成热力图时读取陆地轮廓与陆地掩膜 |
| `assets/G25Tools_simv6_universal.f64.gz` | 383,494 B | 首次开启或运行“通用原生精修”时读取通用模型 |
| `assets/G25Tools_pca_ml.min.js` | 196,908 B | 首次运行 2D/3D/Custom PCA 时读取 `ml@4.0.0` 引擎 |
| `assets/G25Tools_gt_worker.js` | 50,176 B | 首次运行基因型转码时读取 Worker 脚本 |
| `assets/G25Tools_gt.wasm` | 21,944 B | 首次运行基因型转码时读取 openG25 1.0.0 WASM |
| `assets/G25Tools_dendrogram.js` | 30,371 B | 首次切换到聚类树板块时读取 |
| `assets/G25Tools_kc_matrices.json.gz` | 58,639 B | 首次运行 K36/K47 等计算器成分转 G25 时读取全部 49 个矩阵 |

## 外置资源加载与缓存

页面首屏不请求任何外置资源；只有使用对应功能时才按需加载。加载顺序：

1. 内存缓存（同页面重复使用直接命中）；
2. 浏览器 Cache Storage（键 `g25tools-ext-v152390`，按合成地址 `https://g25tools.invalid/ext/<文件名>` 缓存）；
3. 缓存在 GitHub Pages 或任意 HTTP(S) 静态托管下，**优先读取同源 `assets/<文件名>`**；
4. 同源 assets 不存在/校验失败时，回退到 AtomGit API：`https://api.atomgit.com/api/v5/repos/gcw_IfUjeSK8/G25Tools/contents/<文件名>?ref=main`；
5. 每个资源都做长度 + SHA-256 校验（`crypto.subtle` 可用时），校验通过才写入内存与 Cache Storage。

> 直接双击本地 `index.html`（`file://`）时，浏览器通常禁止 `fetch` 读取本地文件，此时会直接回退 AtomGit 联网加载。本版本不是完整离线包：首屏内置 G25 坐标集仍需联网从 Gitee 同步；如需本地离线，建议后续单独制作内联全部资源的离线 ZIP。

## 部署到 GitHub Pages

本包为仓库根目录直铺结构：`index.html`、`assets/` 与 `.nojekyll` 位于仓库根目录，无需构建步骤。

1. 在 GitHub 新建公开仓库（例如 `G25Tools`）。
2. 将本压缩包**解压后的全部文件（含 `assets/`、`.nojekyll`、`.gitignore` 等）**传到仓库根目录：
   - 网页上传：仓库页 → **Add file → Upload files** → 拖入文件并 Commit changes；
   - 或用 git：
     ```bash
     git init
     git add .
     git commit -m "Release G25Tools v1.52.39"
     git branch -M main
     git remote add origin https://github.com/<你的用户名>/<仓库名>.git
     git push -u origin main
     ```
3. 仓库 **Settings → Pages → Build and deployment**：Source 选 **Deploy from a branch**，Branch 选 **`main` / `/ (root)`** → Save。
4. 约 1 分钟后访问 `https://<你的用户名>.github.io/<仓库名>/`。

部署到 GitHub Pages 后，7 个外置资源默认从同仓库的 `assets/` 同源加载，不再依赖 AtomGit 流量；只有同源资产缺失或校验失败时才回退 AtomGit。首屏仍需联网从 Gitee 同步内置坐标集，首次使用基因型转码时再从 Gitee 拉取 openG25 投影权重。

> 注意：不要用 GitHub 网页在线编辑器粘贴 HTML 源码（长文本易截断），请使用 **Upload files** 或 `git push`。

## 功能板块

1. **距离 / 拟合（Distance / Single / Multi）**
   - `Distance`：目标与各参照对象的 25 维欧氏距离（Vahaduo 口径原始 25 维距离，不除以 500），按距离升序输出。
   - `Single` / `Multi`：单源/多源蒙特卡洛拟合（`prepareTarget` / `prepareSource` 500 slots 与 `fastMonteCarlo` 流程）。
   - 素材池：内置参考集（2689 个现代人群坐标）与用户坐标批次混合管理；批次胶囊紧凑流式并排，支持单批删除、一键清空与恢复内置集；超长样本名/文件名完整折行显示且不溢出屏幕。
2. **PCA**：2D PCA、3D PCA 与 Custom PCA；PCA 引擎 `ml@4.0.0` 不再内嵌，首次运行时按需加载（同源 `assets/G25Tools_pca_ml.min.js` 优先），数值结果与 v1.52.38 逐位一致。
3. **热力图**：按 25 维欧氏距离在地图上着色并列出遗传距离最近的人群；陆地轮廓与掩膜外置在 `assets/G25Tools_geo.json.gz`，首次生成热力图时按需加载，热力场与表格结果与 v1.52.38 完全一致。
4. **模拟坐标（G25 坐标生成器）**
   - 原始基因文件本地转码：基于 openG25 1.0.0 转码机制，自动识别芯片类型与覆盖度；支持芯片文本 TXT/CSV/TSV、VCF 与 PLINK 三件套。转码 Worker 与 WASM 外置在 `assets/G25Tools_gt_worker.js` 与 `assets/G25Tools_gt.wasm`，首次转码时按需加载。
   - **PLINK 输入（v1.52.32）**：支持同时选择同一前缀的 `.bed` + `.bim` + `.fam` 三个文件，或上传包含三件套的 ZIP（也兼容普通芯片文本 ZIP）；ZIP 内 `.fam` 展开为逐样本队列。自动校验 `.bed` 头与长度、读取 `.bim` 并与内置 hg19 位点表核对，识别为 GRCh37 后按 `chr:pos` 匹配 678,540 个 openG25 全量位点（不依赖文件头声明 build），否则回退 rsID。GRCh37 主投影仅用 `chr:pos` 键（不因 rsID 缺失或跨染色体映射漏位点）。整份 `.bed` 所有样本均无杂合编码（code 2）时按伪单倍体模式转码，仅跳过杂合率下限检查，其余 QC 保留；存在杂合编码则按常规二倍体质控。低覆盖样本（匹配核心位点不足 50,000）会给出明确错误提示且不影响队列其余样本。**高缺失比例 PLINK（v1.52.34）**：对 GLIMPSE gp95 等阈值填充 PLINK 放宽缺失位点比例检查（仍要求匹配核心位点 ≥50,000，保留等位兼容/冲突/杂合率质控）；PRJEB33028 gp95 600 样本全量实测 600/600 成功，600 行 TXT 正常下载。
   - **低内存流式 PLINK（v1.52.35）**：ZIP 内 `.bed` / `.bim` 改为流式解压与流式解析；`.bim` 不再整份读入内存，`.bed` 解压过程中只保留与内置 G25 匹配的 678,540 个位点（600 样本时由 172,595,853 B 降至 101,781,000 B），且不再产生 ZIP 解压的 `parts[] + out` 双缓冲。`feedPlinkSample` 复用一块 262 KiB 字节缓冲直接写 ASCII 喂入 WASM。批量运行降低队列与结果列表 DOM 重排频率，运行结束后释放 Worker 内 PLINK 缓存。PRJEB33028 gp95 600 样本全量实测：600/600 成功，总耗时 566.2 s，Chromium 进程 RSS 峰值 1,037.2 MB，坐标与 v1.52.34 逐元素 `maxdiff = 0.0`。
   - **转码提速与内存（v1.52.37–v1.52.38）**：GRCh37 PLINK 走快速路径——BED 扫描阶段一次性预映射 678,540 个 G25 位点及 extras 索引，Worker 将 12 B 二进制记录直接批量写入 WASM（`genopack`）替代逐样本拼接约 13 MB ASCII 文本；v1.52.38 起彻底取消纯 rsID 精修基准投影（rawPass），所有样本统一以 chr:pos 全位点投影坐标（`stockCoordinates`）与核心位点数送入通用模型。同机同探针（390×844 Chromium，PRJEB33028 gp95 600 样本）：v1.52.38 136.475 s、600/600 成功、Chromium RSS 峰值 1,114.9 MB；v1.52.39 沿用同一转码内核，Jeju 5 样本端到端对拍 v1.52.38 的 `coords` / `stock` / `stats` 最大差异均为 0。
   - **多样本结果区（v1.52.32）**：完成样本数 ≥ 4 时自动切换为限高滚动小框（`min(58vh, 420px)`），每行含复选框、完整样本名（超长名任意折行且不溢出屏幕）、模型/校准徽章、核心位点覆盖与单行可横向滑动的坐标预览；支持勾选/全选后一键下载 TXT（默认文件名 `SimV6_MothDNA_g25_scaled.txt`，26 列）、下载所选 CSV、复制所选与所选加入素材池。
   - **通用原生精修（v1.52.38 起）**：单一通用模型 `SimV6-universal-1.0`，输入为 chr:pos 全位点 `stockCoordinates`（25 维）与核心位点数 `log(nat)`；线性分支对 26 维标准化输入限幅 ±2 后做 Ridge（alpha=1000）拟合残差；RBF 核分支使用 968 个训练中心（按域均衡抽取：DG 现代 250、DG 古代 51、HO 300、模拟 350、个人 17），`wc=1.0`、`grel=0.5`、`alpha=0.3`，两分支等权（0.5/0.5）叠加到原版坐标。训练集 5,951 行（DG 现代 594、DG 古代 51、HO 2319、模拟掩膜 2970、个人 17），全部使用 Float64 无损打包；推理无 profile / 芯片型号 / 域分支，也无旧“个人保护圈”或“超出模拟先验适用覆盖区间”的误报提示。按个体/域留出协议评估的 L2 距离相对原版比值：组 5 折 DG 现代 **0.930**、DG 古代 **0.994**、HO **0.782**、模拟 **0.941**、个人 **0.841**；整域留出个人 **0.908**；未见 HO 类型 **0.940**；未见 DG 现代类型 **0.974**；5 种模拟掩膜 band 在训练完全不含模拟时 **0.917–0.948**。唯一保守披露：训练集完全不含任何古代标签（整域留出 DG 古代）时比值 **1.020**（+2.0%），有古代训练样本时组 5 折为 0.994；页面不存储、不查表任何样本原生 G25 坐标。
   - 人群加权混合合成 / 成分百分比转换为 G25 坐标，结果可一键送入距离拟合、热力图或素材池。
   - **chr:pos 全位点匹配（v1.52.29 起统一默认，无开关）**：所有芯片文本（TXT/CSV/TSV）均先取前 600 行有效位点用内置 hg19/GRCh37 位点表校验坐标；通过则按 `chr:pos` 匹配 openG25 全量 678,540 位点，不依赖 txt 头部是否声明 build；疑似 hg38/GRCh38 或证据不足时自动回退纯 rsID 匹配并在结果卡注明。VCF 保持原有归一化流程。
   - 导出的主 G25 坐标首列直接写为 `SimV6_` 前缀（无单独“算法版本”输入框），支持切换查看原版坐标。四个子模式（基因型转码 / 人群混合模拟 / 坐标平均 / 计算器成分转 G25）均支持中途打断连续切换，只保留目标面板。
5. **聚类树（Dendrogram）**：G25 欧氏距离层次聚类（UPGMA / WPGMA / 单连接 / 全连接），反映遗传相似性，非家系树；绘图脚本外置在 `assets/G25Tools_dendrogram.js`，首次切到聚类树板块时按需加载。

## 数据与联网边界说明

| 数据 / 功能 | 来源 | 首次是否需联网 | 缓存机制 |
|---|---|---|---|
| 内置 G25 坐标集（首屏同步门控） | Gitee `mothdna/g25-coordinate-set` | 首次打开需联网同步 | 浏览器 Cache Storage（`openg25-builtin-coords-v2-moriopoulos2026`） |
| 7 个外置功能资源（模型/PCA/Worker/WASM/陆地/聚类树/KC 矩阵） | GitHub Pages 同源 `assets/` 优先；缺失时回退 AtomGit `gcw_IfUjeSK8/G25Tools` | 首次使用对应功能时读取 | Cache Storage（`g25tools-ext-v152390`）+ 内存缓存；长度与 SHA-256 校验 |
| openG25 转码投影权重（约 158.8 MB） | Gitee `mothdna/openg25-weight-file` 分卷 / `fj-blanco/openG25` 镜像 | 首次使用原始基因文件转码时下载 | 浏览器 Cache Storage + 分块 SHA-256 校验 |
| 通用原生精修模型（SimV6-universal-1.0） | `assets/G25Tools_simv6_universal.f64.gz`（Float64 无损 gzip，383,494 B） | 首次开启/运行精修时读取 | 同外置资源缓存 |

基因型文件解析、转码、通用精修及所有分析均在浏览器本地完成；除上述资源下载外，不上传个人基因型文件。

## 模型与版本口径说明

- 本版版本号为 **v1.52.39**，坐标算法前缀为 **`SimV6_`**；GitHub 包 `index.html` 大小为 **637,983 B**（gzip -9 约 192,094 B，MD5 `6c76b093fa0c6de6d71c39fc9cc9697a`）；独立单文件版 `G25Tools_v1.52.39.html` 为 **636,926 B**（gzip -9 191,770 B，MD5 `83650347be2b0ee46c7e53581232365a`）。
- v1.52.39 仅做瘦身与外置按需加载，不改变算法口径：模型与独立单文件版完全相同（Float64 无损，50,147 个参数，`Ntrain=5951`），与 v1.52.38 逐位一致（Jeju 5 样本转码 `coords/stock/stats` 最大差异 0；模型/PCA/KC/热力图/聚类树回归 `deep_diff=0`）。
- **回归验证**：Chromium、Firefox、WebKit 三引擎本地回归通过；Chromium/Firefox/WebKit 均验证首屏 0 个外置资源请求、模型/ PCA / KC / 热力图 / 聚类树 / 转码引擎与 v1.52.38 数值一致、Cache Storage 二次打开不重复请求；真实联网测试（独立 HTML 通过 http 与 file:// 打开）7 个 AtomGit 资源全部 200；GitHub 包在 GitHub Pages 同源 `assets/` 模式下 7 个资源均从同源读取、0 个 AtomGit 请求。
- **严格评估协议与模型能力边界**（沿用 v1.52.38）：按个体分组 5 折（`rng=20270102`，同一 person 不跨折）；整域留出（训练完全不含 personal 17 / DG 古代 51）；未见类型留出（fold0 留出且训练删除整域 HO 或 DG 现代）；模拟掩膜 band 留出两种协议。组 5 折五个域均 ≤ 原版（0.782–0.994）；整域留出 DG 古代（训练零古代样本）为 1.020，属当前 51 个古代训练样本能力边界，已如实披露。
- 完整性校验：`md5sum -c MD5SUMS`（覆盖 `index.html` 与 `assets/` 下 7 个文件）。

## CHANGELOG

详见 [`CHANGELOG.md`](./CHANGELOG.md)。

## 数据来源与致谢

- **openG25**（<https://github.com/fj-blanco/openG25>）：原始基因型到 G25 25 维坐标的开源转码机制。
- **G25（Global25）坐标体系**：25 维遗传坐标投影框架；内置人群坐标集托管于 Gitee `mothdna/g25-coordinate-set`。
- **Vahaduo / custompca**（<https://github.com/vahaduo/custompca>）：距离与蒙特卡洛拟合口径、PCA 数值引擎来源参考。
- **ml@4.0.0**、**fflate 0.8.2**：数值计算与解压库（均 MIT License）；`ml@4.0.0` 外置在 `assets/G25Tools_pca_ml.min.js`，`fflate` 仍内联在 `index.html`。

## 免责声明

本工具输出的遗传距离、祖源拟合比例、坐标模拟与聚类结果仅供群体遗传学探索与个人参考，不构成医学诊断、法医学结论或家系血缘证明。

## License

MIT License（详见 [`LICENSE`](./LICENSE)；第三方组件 `ml@4.0.0` 与 `fflate` 同为 MIT License）。
