# NOVA GX9 v15.0 · 重磅重构版（半透明胶卷预览 / 胶片光晕 / LUT 管理与机内降维转换 / 屏显校色 / 极简 HUD & 直方图优化）

适用于 **Panasonic LUMIX DC-GX9 / GX7 Mark III（`MC282`，官方固件 v1.5 / `0x0151`）**。

> [!IMPORTANT]
> **从 v14.1 / v12.0 升级务必同时替换 SD 卡根目录的 `GX9LDR.BIN` 与 `NOVAUI.BIN`（两个文件）！**
> - 本版本新增了多个页面中文字形（`性/化/晕/管/理/长` 等），**必须同步更新 `NOVAUI.BIN`**，否则新页面文字会缺字。
> - `NOVALUTS.BIN`（胶卷库）与 v14.1 完全一致，可保留；原有 `GX9CFG.BIN` 完全向后兼容（100% 保留原有微调配方与设置）。
> - 替换后请先备份旧文件，**拔掉相机电池等待约 30 秒冷启动**。完整运行包请下载 `NOVAX9-Studio-v15.0-SDCard.zip`。

---

<p align="center">
  <img alt="NOVA GX9 v15.0 界面总览" src="https://raw.githubusercontent.com/xwx-maker/nova/nova-gx9/docs/gx9-studio/images/v15_overview_collage.png" width="96%">
</p>

---

## 一、相比 v14.1 全部重磅新增与核心优化

### 1. 取景长按 `DISP` 直达 & 全新半透明左侧纵向胶卷预览页
- **取景态长按 `DISP` 直达预览**：无论是原厂取景画面还是极简 3:2 HUD，**长按 `DISP` 键**即可直接呼出胶卷预览页，无需先开主菜单；短按 `DISP` 依然完整回放给原厂切换取景信息显示。
- **全新半透明磨砂玻璃纵向列表**：彻底移除了旧版底部横幅，重构为屏幕左侧 `248×432` **极简半透明纵向 LUT 列表**（背景约 56% 磨砂透视，选中条目高对比提示条与箭头），右侧保留大面积无遮挡实时取景画面。
- **一步直达微调**：在预览页 `↑/↓` 或波轮实时切换胶卷（支持长按连续滚动），`←` 切换分类，选中当前胶卷后按 **`→`** 直接进入 **「胶卷微调」**，调完按 `DEL` 顺滑返回预览页。

<p align="center">
  <img alt="左侧半透明纵向胶卷预览页" src="https://raw.githubusercontent.com/xwx-maker/nova/nova-gx9/docs/gx9-studio/images/v15_peek_vertical.png" width="48%">
  <img alt="全新 v15.0 主菜单" src="https://raw.githubusercontent.com/xwx-maker/nova/nova-gx9/docs/gx9-studio/images/v15_home.png" width="48%">
</p>

### 2. 全新主页面布局、按键逻辑与无感浏览
- **主页按键重构**：主页按 **`DISP`** 进入 **胶卷预览页**，按 **`Fn1`** 进入 **胶卷架**。
- **主页布局重整**：原「应用浓度」迁入「胶卷微调」，原位置一分为二改为并排双入口卡片：**「胶卷架」** 与 **「个性化」**，信息区同步展示当前胶卷的浓度、对比、颗粒与光晕参数。
- **胶卷架无感浏览**：在胶卷架（`UI_PAGE_SHELF`）切换分类、浏览或单击瓷砖时**不再实时应用 LUT**，只有按 **`SET`**（或再次点击已选中瓷砖）才会真正应用该胶卷，避免浏览卡顿与误切。
- **未启用防误开**：在主菜单当前 `LUT 关` 状态下切换浏览其他胶卷，只更新选中目标与介绍卡片，**不会自动启用 LUT**。
- **胶卷架按 `DISP` 切换预览**：在胶卷架页面任意焦点按 **`DISP`** 即可直接切换至左侧半透明胶卷预览页，按 `DISP`/`DEL` 退出时自动回到胶卷架。

### 3. 胶卷微调重构 & 新增真实机内「胶片光晕 (Film Halation)」
- **精简聚焦胶片质感**：移除微调页内不常用的「微调色温 / 色调」，将 **「应用浓度」**（原主页）与 **「胶片颗粒」**（原工具页）整合至微调页，并新增 **「胶片光晕 (0 ~ 9)」**，形成 6 项核心胶片配方控制：
  `应用浓度` · `微调对比度` · `微调饱和度` · `胶片颗粒` · `胶片光晕` · `胶片白平衡` + `保存 / 重置`。
- **胶片光晕机内渲染引擎（Zero-FPU / 1.4 KiB BSS）**：
  - 模拟 CineStill 800T 等去防光晕层电影胶片的乳剂红橙反射效应：在硬件直出 JPEG 的 YUV 管线中（颗粒叠加前，兼容 NV16 / NV12），以自适应网格（20MP 下 32px 单元）提取高光超限区域（`max+avg` 混合，细小霓虹灯点亦可自然触发）→ 水平两遍 `[1,4,6,4,1]>>4` + 垂直 `[1,2,2,2,1]>>3` 近似圆对称高斯模糊 → 暗区整块零拷贝跳过保证直出速度 → 双线性上采样叠加暖红橙色晕（`Y+ / Cb- / Cr+`）并保护最亮高光核心不偏色。
  - 复用 `gx9_recipe_t` 预留字节存储，与旧版 `GX9CFG.BIN` 100% 二进制兼容。

<p align="center">
  <img alt="重构胶卷微调页与胶片光晕" src="https://raw.githubusercontent.com/xwx-maker/nova/nova-gx9/docs/gx9-studio/images/v15_finetune_halation.png" width="48%">
  <img alt="独立个性化页面" src="https://raw.githubusercontent.com/xwx-maker/nova/nova-gx9/docs/gx9-studio/images/v15_personalization.png" width="48%">
</p>

### 4. 独立「个性化」页面 & 直出水印升级
- **新增独立「个性化」入口**：将 **主题颜色（8 套主题可点色板）**、**直出水印开关**、**水印编辑** 从「显示」设置整体迁出并独立成页；「显示」设置同步精简为 6 项免滚动列表，并展示取景长按操作指引。
- **居中白框新增 `LUMIX` 红色 L 字标**：在「水印编辑 → 居中白框 → 水印图标」中可自由切换 **M43** 与 **LUMIX** 两种徽标；关闭 LUT 或浓度为 0 时水印自动回退机身信息不带无效胶卷名；HUD 与水印移除异常焦段显示，保留光圈 / 快门 / ISO。

### 5. 全新「LUT 管理」与机内一键 `33位 → 17位 / 9位` 加速转换（零闪烁黑屏进度条）
- **exFAT 长文件名 `.cube` 直读修复**：彻底解决松下 exFAT 卡放进 `LUTS/` 的原名 `.cube`（>8.3 文件名）加载不出的问题——直接通过底层 `opendir + exfat_next` 枚举，支持任意原名 `.cube / .cub` 文件直接拖入 `LUTS/`（无需改名 `1.CUB`，上限 24 个）。
- **LUT 管理独立启用筛选**：工具页「我的 LUT」升级为 **「LUT 管理」**，可对 SD 卡上的每个 `.cube` 独立开关启用/禁用（持久化至 `A:\GX9LMGR.BIN`，新导入文件默认启用），**只有启用的 LUT 才会出现在胶卷架与预览列表中**。
- **机内一键 33 位转 17 位 / 9 位（彻底告别 33 位切换卡顿！）**：
  - 每条 LUT 右侧直观显示当前规格标签（`33位` 琥珀色提示 / `17位`、`9位` 绿色快速标签），按 `←/→` 切换目标规格，按 **`DISP`** 一键批量转换。
  - 在 8 组真实 33 位 `.cube` 映射至 GX9 硬件 9×9×9 YCbCr 3D LUT 的实测对比：

  | 目标规格 | 单文件体积 | 机内加载提速 | 映射到 GX9 硬件 LUT 精准度 | 适用场景 |
  |---|---|---|---|---|
  | **17 位（默认推荐）** | ~130 KB | **约 8×**（~80–120 ms） | **95.2%–98.0% 完全一致**（最大偏差 1–2/63，视觉近无损） | 兼顾极高色彩还原与流畅切换 |
  | **9 位** | ~19 KB | **约 50×**（~15–20 ms） | 83.3%–90.3% 一致（高饱和角落轻微平滑） | 追求极致零延迟秒切 |

  - **零闪烁纯黑屏进度条**：转换期间自动将双 OSD 缓冲切换为纯黑屏 + 居中平滑进度条（`gx9_hud_before()` 在硬件翻页前无锁直绘，彻底杜绝转换计算时的屏幕闪烁），并实时显示当前文件数与百分比，全程不占用额外 BSS，且在 RAM 中 100% 重采样校验完成后才安全写回 SD 卡。
- **「我的 LUT」按名称排序 + `Fn1` 机内重命名**：
  - 胶卷架「我的 LUT」移除了繁琐的分组编辑，改为按 **`Fn1`**（或点击左下角按钮）弹出 **4×10 机内虚拟键盘**重命名导入的 LUT（支持 20 字符，`AF/AE 锁` 一键重置），持久化保存且不改动 SD 原文件名。
  - 所有自定义 LUT 在胶卷架、预览页、LUT 管理中严格按**显示名称 A→Z 排序**，重命名后即时重排且焦点自动跟随。

<p align="center">
  <img alt="LUT 管理与一键 33 转 17/9 位" src="https://raw.githubusercontent.com/xwx-maker/nova/nova-gx9/docs/gx9-studio/images/v15_lut_manager.png" width="48%">
  <img alt="零闪烁纯黑屏转换进度条" src="https://raw.githubusercontent.com/xwx-maker/nova/nova-gx9/docs/gx9-studio/images/v15_cvt_progress.png" width="48%">
</p>
<p align="center">
  <img alt="胶卷架我的LUT与Fn1重命名" src="https://raw.githubusercontent.com/xwx-maker/nova/nova-gx9/docs/gx9-studio/images/v15_shelf_mylut.png" width="48%">
  <img alt="机内LUT重命名虚拟键盘" src="https://raw.githubusercontent.com/xwx-maker/nova/nova-gx9/docs/gx9-studio/images/v15_rename_keyboard.png" width="48%">
</p>

### 6. 全新「屏显校色」（24 色 sRGB 色卡 + 15 轴 RGB 精调 + LCD 实时微调）
- **工具 → 屏显校色**：内置 24 块标准 sRGB 色卡、16 级灰阶、色块编号与实时 RGB 数值（配套离线手机对照页 [`gx9-studio/tools/cal_phone_chart.html`](https://github.com/xwx-maker/nova/blob/nova-gx9/gx9-studio/tools/cal_phone_chart.html)）。
- **15 项精细调校（±50）**：明度、对比度、饱和度、色温（蓝/黄）、色调（品红/绿）、中间调，以及 R/G/B 三通道独立的 Gain（增益）/ Offset（偏移）/ 饱和度；支持 `SET` 原色对比、`DISP` 色块放大、`AE` 重置、长按左右加速连调与右侧滚动条触控。
- **后屏 LCD 实时 RAM 调整**：在后屏进入校色页按 **`Fn1`** 可切入 `LCD / RAM` 实时模式，临时微调机身 LCD 显示表现（不写入原厂 Flash/EEPROM，再按 `Fn1` 或关机即复原）。

<p align="center">
  <img alt="24色 sRGB 屏显校色" src="https://raw.githubusercontent.com/xwx-maker/nova/nova-gx9/docs/gx9-studio/images/v15_cal_chart.png" width="48%">
  <img alt="15轴 RGB 独立精调" src="https://raw.githubusercontent.com/xwx-maker/nova/nova-gx9/docs/gx9-studio/images/v15_cal_rgb.png" width="48%">
</p>

### 7. 原厂直方图压缩优化 & 极简 3:2 HUD 升级
- **原厂直方图精巧压缩**：在内存中对松下原厂直方图的柱高、框高与拖动下边界做精细化缩放（保持 64 柱清晰度，标称高度减半并拓展下边界），配合极简 HUD 显示更和谐不遮挡构图（代码指纹校验不匹配时自动回退原厂行为）。
- **极简 HUD 视觉与性能打磨**：去除自绘直方图采样开销，直接沿用原厂平滑图层（请在原厂菜单开启直方图）；优化左侧字号、抗锯齿与间距，自动白平衡拆分为两行 `A / WB`，底部参数去焦段更整洁；同步改进慢速读卡时的休眠唤醒误判防护。

<p align="center">
  <img alt="极简 3:2 取景 HUD" src="https://raw.githubusercontent.com/xwx-maker/nova/nova-gx9/docs/gx9-studio/images/v15_hud_minimal.png" width="48%">
  <img alt="居中白框 LUMIX 徽标直出水印实样" src="https://raw.githubusercontent.com/xwx-maker/nova/nova-gx9/docs/gx9-studio/images/v15_wm_lumix_frame.png" width="48%">
</p>

---

## 二、安全、性能与内存验证

- **ARM 固件构建校验**：
  - `GX9LDR.BIN`：`131,168 B`（`128.1 KiB`，远低于 `224 KiB` 映像上限）
  - `__bss_end`：`0x047dee30`（严格低于 `0x047df000`，距 `0x047e0000` 闪存引导区保留 **`4,560 B / 4.5 KiB`** 安全隔离带）
  - **0 条 VFP/NEON 浮点指令**（纯定点零浮点），10 条 Thumb-2 BL 跳板全部位于有效跳转窗内。
- **字库资源**：`NOVAUI.BIN` = `320,612 B`（低于 `321,536 B` RAM 上限），全界面中文零缺字。
- **离线自动化测试**：`test_catalog`（exFAT 枚举/长文件名/排序）、`test_host`（ISP/色卡/矢量图/胶片颗粒/胶片光晕对称性/33→17 & 33→9 重采样往返校验/HUD/半透明预览）、`sim_ui`（全部 14 页 1:1 渲染与全屏触控命中校验）全部通过。

---

## 三、文件清单与 SHA-256 校验

| 文件 | 大小 | SHA-256 | 说明 |
|---|---:|---|---|
| `GX9LDR.BIN` | 131,168 B | `955eb9f2b30f9068dfe060187d419b9a2764261bb1f815a16bb8be72eda1c321` | **必更** — NOVA GX9 v15.0 主程序 |
| `NOVAUI.BIN` | 320,612 B | `7c8bb4e1f03a546e0a585956f7546460e3cd4e4805e2f8129231466789e9fdb0` | **必更** — v15.0 中文字库/图标/胶卷罐/Futura 水印资源包 |
| `NOVALUTS.BIN` | 721,120 B | `bd14acf9eec5be24b6e6ba1f49c0d7b253ea66fe0b229aa640fe01d9875343a8` | 精选胶卷 3D LUT 库（与 v14.1 一致） |
| `NOVAX9-Studio-v15.0-SDCard.zip` | ~688 KB | `cbd0a433e825565ffa06c652d0e0e5df81146c5aa498639237858a5c9eb84a20` | 完整 SD 卡运行时一键包（含以上 3 文件与 `LUTS/` 目录） |

源码构建请在 `gx9-studio` 目录运行 `sh build.sh`。下载文件可使用 `SHA256SUMS.txt` 核对。

[对照 v14.1 源码](https://github.com/xwx-maker/nova/compare/nova-gx9-v14.1...nova-gx9-v15.0) · [v14.1 回退下载](https://github.com/xwx-maker/nova/releases/tag/nova-gx9-v14.1)
