# 圆明三园 · 第四次精修 / Yuanmingyuan V4

十四组外檐、可进入的内檐和水工剖观。三园总览延续第二版的山水及远景底版；细化后的十四组按原共同米制坐标配准。其余建筑、景观与地形仍分级示意，不是全园实测或遗址现状。

## 图册与下载

[V4 发布页（模型八卷）](https://github.com/Xhou-J/interesting-3d-modeling/releases/tag/yuanmingyuan-v4) · [图册 PDF](https://github.com/Xhou-J/interesting-3d-modeling/releases/download/yuanmingyuan-v4/Yuanmingyuan-V4-Atlas.pdf) · [31 张原图](https://github.com/Xhou-J/interesting-3d-modeling/releases/download/yuanmingyuan-v4/Yuanmingyuan-V4-RENDER.zip) · [离线预览 ZIP](https://github.com/Xhou-J/interesting-3d-modeling/releases/download/yuanmingyuan-v4/Yuanmingyuan-V4-PUBLIC.zip) · [SHA-256](https://github.com/Xhou-J/interesting-3d-modeling/releases/download/yuanmingyuan-v4/Yuanmingyuan-V4-SHA256SUMS.txt)

## 打开
1. 只看模型，把 `BUNDLE.zip.001` 至 `BUNDLE.zip.008` 放进同一目录。使用 7-Zip 从 `.001` 打开（必要时先「合并文件」），或按 [下载说明](https://github.com/Xhou-J/interesting-3d-modeling/releases/download/yuanmingyuan-v4/Yuanmingyuan-V4-download.txt) 用二进制顺序合并，核对整 ZIP 的 SHA-256，再解压并保留 `model/` 结构。若还要原图与离线预览，把另外两个包解到同一目录。`SHA256SUMS.txt` 列出整套文件散列；只下载模型时，仅核对其中 `model/` 的文件。
2. 用 Blender 4.3.2 打开 `model/Yuanmingyuan_v4.blend`。在场景栏选“00”快速远览、“01”四修共基准叠合，或“11—24”分组机位。要改某组时，直接在同目录打开该组 `.blend`，保存后重新打开总工程即可看到更新。贴图已打包，无需额外插件。
3. 看室内时可先选对应“内檐”机位、按小键盘 `0` 切入相机角度；在视窗选择「视图 → 导航 → 行走导航」，用鼠标转向、`W/A/S/D` 移动，`Esc` 退出并返回原视角。方壶可选择“西侧折梯”从楼梯起步。大水法为露天，不设室内机位，配套为构造近观。详见 [Blender 行走导航手册](https://docs.blender.org/manual/en/4.3/editors/3dview/navigate/walk_fly.html)。
4. 顶部“场景”另有剖观或特定时段证据方案。方壶的上下层实体断面另存于 `model/Fanghu-Section_v4.blend`，可单独展开、旋转和编辑；它不改完整正殿，断面设色不代表历史。可在大纲视图识别 A/B 分层，再在文本编辑器打开各组证据卡核对。

实体视图会简化表面，方便编辑。看木纹、瓦釉和砖缝时，先打开对应的单体，再切到“材质预览”；看整套灯光可以直接打开随包原图，无需重新计算全园。 V4 的可编辑源是 Blender 工程；旧版 GLB 仍属于旧版，不能用来检查这次补作的内檐与材质。

A 有可定位的同址资料（只针对具体项）；B 是同期材料、读图模型与类型推定；C 为证据缺口和未做部分。道咸时期是总体参照，不假定所有建筑出自同一瞬间。1754谐奇趣九扇屏另列；大水法露天；海晏堂展示水工后部剖面而非虚构宴厅。

[证据覆盖](docs/证据覆盖.md) · [留白清单](docs/四修范围与留白清单.md) · [逐组材质依据](docs/材料出处与模型口径.md) · [园级定位](docs/园级定位与模型说明.md) · [预览及逐组导航](previews/index.html) · [来源与许可](LICENSE-SOURCES.md) · [原图与工程校验](docs/原生渲染源与分发核验.csv) · [文件散列](SHA256SUMS.txt)

## English

The master links fourteen editable landmark models. The three-garden terrain and unselected structures retain their earlier indicative detail level. Packed PBR materials, physical mesh details and evidence notes are included. A denotes site-specific evidence, B denotes comparative reconstructions, and C denotes omissions. This is a research reconstruction, not a topographic survey, documentary photograph, or archival scan package.
