# 作品集网站（渲染向游戏 TA 版）

技术美术（**UE 5.9 渲染向 / 工具管线**）个人作品集站点。首屏直出 **54 秒精剪综合主片**（`assets/hero-reel.mp4`，`12.70 MB`），整站总体积 **`31.94 MB`**（部署体积 `31.92 MB`，严格 ≤ 35 MB）。

## 文件与资源清单

| 文件 | 说明 |
|---|---|
| `index.html` | 唯一页面。CSS / JS 全部内联，零构建依赖，沿用深青工程风设计令牌 |
| `assets/hero-reel.mp4` | 首屏综合主片（1920×1080 24fps H.264，54.00s，12.70 MB，含环境音，`+faststart` 流式起播） |
| `assets/hero-reel-poster.jpg` | 主片封面与 `og:image`（1600×900，无 HUD 广角雨巷扫描脉冲） |
| `assets/w1-*.jpg`（5 张） | 作品 1：Clear/Storm 滑块图、Debug 通道拼板、Manny 蕨类 WPO 对比、材质架构图 |
| `assets/w2-*.jpg`（4 张） | 作品 2：RDG 成片与 Sobel 边缘掩码滑块图、脉冲扩散序列、TSR 67% 对齐对比 |
| `assets/w3-*.jpg`（5 张） | 作品 3：15 光源 VSM vs MegaLights 滑块图、GPU Pass 堆栈拆解、VSM 缓存页热图、双门禁仪表盘 |
| `assets/w4-*.jpg`（6 张） | 作品 4：樱花鸟居溪谷昼夜滑块图、高精度参道与鸟居石墩、官方 Quinn 与太鼓桥/手水舍、瀑布层理巨岩、2×2 TA 拆解与中文 Slate HUD 拼板（1600×900，共 1.32 MB） |
| `assets/flow-01..11.jpg` 等 | 工程底座（UE 5.4 宿舍消防毕设 11 帧交互播放器 + 改前/改后 UI 滑块 + 12 机位验收拼图） |
| `assets/hw-01.mp4` | 作业 1：UE5 `ThirdPersonMap` 实机演示录像（1920×1080 60fps H.264，8.97s，4.86 MB，由原片 AV1 13.42 MB 转码，`+faststart`） |
| `assets/hw-01-poster.jpg` | 作业 1 封面图（1600×900，109.9 KB） |
| `assets/hw-02.mp4` | 作业 2：UE5 角色形态切换与跳跃交互实录（1920×1080 60fps H.264，12.70s，5.71 MB，由原片 AV1 18.21 MB 转码，`+faststart`） |
| `assets/hw-02-poster.jpg` | 作业 2 封面图（1600×900，98.6 KB） |
| `assets/hw-03-exploded.jpg` · `assets/hw-03-assets.jpg` | 作业 3：UE5 `C02` 关卡「狂徒」步枪 13 部件爆炸拆解视图与内容浏览器资产图（1920×1059，共 276.9 KB） |
| `assets/hw-04-bp.jpg` · `assets/hw-04-assets.jpg` | 作业 4：UE5 `C04` 工程极氪（Zeekr 001）`BP_Zeekr` 蓝图视口与内容浏览器 55 项材质资产图（1920×1059，共 310.6 KB） |
| `作品集网站二维码.png` | 线上站点二维码（`2296×2296` px） |

> 历史冗余大文件（原 `hero-demo.mp4` 19.4 MB、`scene-exterior.png`、`accept-sheet.png`）与改版前 `index.html`/`README.md` 已完整备份至同级目录 `../作品集网站_bak_20261222/`。

## 页面结构

采用 **门户主页 + Hash 路由独立详情视图**（仍为单文件零构建 `index.html`，兼容双击 `file://` 与静态 HTTP 部署）：

- **主页 `#/`（紧凑 2 屏）**：首屏（个人定位 + 54s 主片与 4 章节跳转 + 5 项核心指标） → 作品目录索引（3 列核心渲染卡片 + 2 列工程底座与管线/关于入口） → 精简联系条
- **核心渲染专题 `#/work/01` · `#/work/02` · `#/work/03` · `#/work/04`**：独立视图，支持同组 Tab 切换与上下翻页（含对比滑块、ProfileGPU 图表、TA 拆解拼板与源码链接）；`WORK 04` 为「樱花鸟居溪谷」二次元风格化渲染与 33 个高精度程序化 GLB 专题
- **工程底座 `#/dorm`**：UE 5.4 宿舍消防实训毕设（11 帧交互播放器 + 6 模块交互矩阵 + 技术剖析）
- **管线与工程佐证 `#/pipeline`（`#/pipeline/01`–`04`）**：4 案例 Tab 独立切换（程序化建模 / Lightmap UV1 / 12 机位验收 / 纯 C++ UMG）
- **作业栏 `#/homework`（`#/homework/01`–`04`）**：独立课程与阶段作业归档栏目，当前收录作业 1（UE5 场景漫游与基础交互）、作业 2（UE5 角色形态切换与跳跃交互）、作业 3（UE5 步枪「狂徒」部件拆解与蓝图结构）与作业 4（UE5 极氪 Zeekr 001 蓝图与材质展示）
- **关于与联系 `#/about`（`#/contact`）**：能力结构、工作方法、交付物与联系方式（保留页内快捷锚点跳转）

## 数据口径

- **UE 5.9 渲染专题（RTX 4060 Laptop，1920×1080）**：直接对齐 Work1 工程 `Docs/Work2/work2_ab_metrics.json`、`Docs/Work3/dual_gate_report.json`、`Docs/Work3/shader_metrics_after.json` 与 `Docs/metrics_summary.md`。
- **代码行数（非空行口径）**：DormCampus（UE 5.4）`62,945` 行 + Work1（UE 5.9 `Source/` + `Plugins/TacticalScanPass/`，71 文件）`11,652` 行 + Work2（UE 5.9 `Source/`，15 文件）`2,515` 行 = **`77,112` 行 C++/HLSL**（另附 Work2 `Tools/` Python 程序化建模与关卡脚本 `6,018` 行）。

## 本地预览

双击 `index.html` 或使用 Python 静态服务：

```powershell
python -m http.server 8765 --bind 127.0.0.1 --directory "c:\Users\123\Documents\deepseek-harness\default-workspace\作品集网站"
```
