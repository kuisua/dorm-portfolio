# 作品集网站

技术美术（渲染 / 工具向）作品集。主案例是毕业设计「UE5 宿舍火灾灭火实训仿真系统」，页面首屏之后即为它预留了整块演示视频位。

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 唯一页面。CSS / JS 全部内联，改完直接刷新即可预览 |
| `assets/hero-demo.mp4` | 首屏右侧实机演练录屏（1280×720 30 fps H.264，3′43″，由 `Desktop 2026.12.07 - 14.47.52.01.mp4` 转码压缩，含语音音效） |
| `assets/scene-fire-clean.jpg` | 首屏视频封面图与实机 HUD 截图（1920×1080，二期纯 C++ UMG + 双持干粉灭火器喷射） |
| `assets/scene-exterior.jpg` | 六层宿舍楼外景（1600×900，由同名 `.png` 压缩而来；`.png` 原图保留但页面不再引用） |
| `assets/scene-corridor-clean.jpg` | 疏散段 · 绿色导引带与箭头（1920×1080，火情 0% 熄灭后实机截图） |
| `assets/accept-sheet.jpg` | 12 机位验收拼图（由同名 `.png` 压缩） |
| `assets/flow-01-menu.jpg` … `flow-11-end.jpg` | 交互全流程 11 帧（1600×900），整合 R60 与 12-07 PIE 实拍 `out/DormCampus/Evidence/Interactive1080p/`（新版教程门控主菜单、3D 空间指引与火源耐受、断电疏散折叠 HUD、双手喷射、湿毛巾持握互斥、捂鼻低姿弯腰联动、5 轨设置面板、暂停与 10 项语音复盘结算页） |
| `assets/ui-before-end.jpg` | 界面重构「改前」结束页，取自 `Evidence/R58/pie_r58_flow_1920x1080_03_end_screen_at_exit.png` |

## 结构

首屏 → **主案例**（标题 / 11 帧交互流程播放器 / 四条指标 / 6 项核心交互系统矩阵 / 五段式正文）→ 支撑案例 01–05（程序化建模、Lightmap UV、12 机位验收、纯 C++ UMG 界面体系重构、Shader 在研）→ 能力 → 方法 → 交付物 → 联系。

交互：训练流程播放器（11 帧自动轮播、悬停/离屏暂停、← → / 空格 / 触屏滑动、5 个章节跳转）、改前/改后拖动对照、全站图片灯箱（Esc / ← →）、指标数字滚动、顶部阅读进度、回到顶部、移动端汉堡菜单；尊重 `prefers-reduced-motion`。

## 接入演示视频

视频位在 `index.html` 的 `#feature` 段里，目前是 11 帧的流程播放器 `.player`。把成片命名为 `demo.mp4` 放进 `assets/`，然后用下面这段替换整个 `<div class="player">…</div>`（连同 `#chips`，源码里已留注释；也可以保留播放器，把视频放在它下方）：

```html
<video class="video-slot" controls preload="metadata" poster="assets/scene-fire-clean.jpg">
  <source src="assets/demo.mp4" type="video/mp4">
</video>
```

建议：16:9、H.264、≤ 20 MB（发布包上限 50 MB）。封面图可换成任意一帧，路径保持相对路径。

## 数据口径

所有数字取自工作区实测记录，与 `STATUS.md`、`out/DormCampus/Saved/Logs/DormCampus.log`、`out/tmp/accept_final16_stats.json` 对齐。

代码行数口径：`out/DormCampus/Source/DormCampus/` 下 `.cpp/.h` 的**非空行**，`Tests/` 单列。2026-12-07 工作区实测为内核 124 文件 / 49,397 行 + 测试 39 文件 / 13,548 行 = **62,945**，自动化 **195** 项（31 套件）0 失败；音频系统 `DormAudio` 共 64 个逻辑音频 ID，评分体系为 10 项×10 分 = 100 分。

注意：`STATUS.md` §2.6 的 65 盏点光 / 782,970 B BuiltData 是 2026-11-02 的那一轮，已被 `4e378af` 回退；对外材料一律用现役 32 盏点光。

改数字时三处一起改：本页指标条、对应案例的「结果」行、`build_resume.py` 的 `RESUME`。

## 预览与发布

本地直接双击 `index.html` 即可。发布（会得到可分享的网页链接）：

```powershell
Set-Location -LiteralPath "C:\Users\123\Documents\deepseek-harness\default-workspace\作品集网站"
lark-cli apps +deploy --file-path ./index.html
```

已有应用复发时带 `--app-id app_17k6xamc7ed`，避免新建。
