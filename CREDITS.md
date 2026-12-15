# 《赴光》素材与署名

献给 @fùfu

## 图片与图解

[sources.json](sources.json) 收录 189 条图像与图解来源，逐项列出作品、作者、许可或来源说明、原始地址及采集日期。也可在「读本」的「图片与致谢」中查阅。`file` 是书内标识，清单包含仅用于制作的参考图。图解的链接指向绘制依据，`#03-exposure` 指向书中的曝光演示。

- 开篇远山取自 Alex Fu 的《Black and white fog foggy 234272》（CC0 1.0）。镜筒与镀膜反射由 @CC 绘制，清单中以制作脚本 `tools/barrel.py` 标记。
- 涩谷夜景由实拍照片分层合成。Antonio Tajuelo 的路口照片（CC BY 2.0）经过分区投影和调色。出租车和路面纹理取自 Syced（CC0 1.0），厢车和深色轿车取自 Jakob Lazzaro 的《Shibuya》（CC BY 2.0），车辆另做抠图和修饰。
- 构图和读本中的图片按版面缩放、裁切或转换格式。引线、动画及交互图解由《赴光》制作，图解内使用的照片保留各自署名和许可。

引用时请保留对应条目的作者、来源、许可和修改说明。采用相同方式共享许可的作品，其改编部分沿用相应许可。

- [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) 及标为 Public Domain 或 PD 的条目，详见各自来源页。
- CC BY 采用 [2.0](https://creativecommons.org/licenses/by/2.0/)、[3.0](https://creativecommons.org/licenses/by/3.0/) 或 [4.0](https://creativecommons.org/licenses/by/4.0/)。
- CC BY-SA 采用 [2.0](https://creativecommons.org/licenses/by-sa/2.0/)、[2.5](https://creativecommons.org/licenses/by-sa/2.5/)、[3.0](https://creativecommons.org/licenses/by-sa/3.0/) 或 [4.0](https://creativecommons.org/licenses/by-sa/4.0/)。

## 后期练习

十组拍摄文件与参考成片来自九位摄影师在 PIXLS.US「Play Raw」的首帖。点练习名可查原帖和授权。用表中标识可在 [sources.json](sources.json) 找到每组的 `-base.jpg` 和 `-reference.jpg`，以及对应输入文件的地址与 SHA-256。

| 练习与原帖 | 摄影及参考成片 | 标识 |
|---|---|---|
| [雾河初光](https://discuss.pixls.us/t/foggy-river-morning/55565) | Steve (123sg) | `river` |
| [路灯下的猫](https://discuss.pixls.us/t/a-cat-under-the-streetlights/25707) | Alexander (a286) | `cat` |
| [树隙日出](https://discuss.pixls.us/t/fog-against-the-sunrise/21892) | Eduardo Battaglia | `sun` |
| [柏林蓝调](https://discuss.pixls.us/t/berlin-alexanderplatz/50068) | Ogven | `berlin` |
| [逆光花田](https://discuss.pixls.us/t/poppy-sunset-goes-pop/58581) | Yannic (mino) | `poppy` |
| [雪脊行迹](https://discuss.pixls.us/t/first-ski-touring-of-the-year/63065) | Bapt | `ski` |
| [一滴青绿](https://discuss.pixls.us/t/a-drop-of-green/57905) | Yannic (mino) | `drop` |
| [京都赛马](https://discuss.pixls.us/t/a-day-at-the-races/61493) | Gerd | `race` |
| [雨夜街角](https://discuss.pixls.us/t/night-photo-grading/40918) | Tony Barrett (TonyBarrett) | `night` |
| [暮云入湖](https://discuss.pixls.us/t/blue-i-mean-black-hour/62353) | Len Philpot (lphilpot) | `lake` |

照片沿用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。练习底图经 RAW 解码、配准、裁切和缩放。柏林、猫和雨夜另做降噪，柏林及雨夜调整暗部，水滴清理了背景杂点。导出的 JPEG 在注释中写入作者、作品、原帖、改动和许可。转发平台可能清除注释，分享时请在图注中保留这些信息，并注明自己的改动。

作者的编辑记录和成片用于离线拟合。每张底图使用一套全图共用的网络，输入 40 个颜色、明暗和边缘特征，不含绝对坐标或主体、天空选区。十组预设均只用全局调整。

网站与离线版均保留作者出处、拟合系数、色调引导表与通道直方图。浏览器据此从底图生成模拟成片，发布包不含作者成片像素。

### 后期工具参考

调节项的分类和使用方式参考 storytold 的 [PhotoCraft 显影工作区](https://github.com/storytold/photocraft/blob/24f7bc39ed03efe591ce38ff14d0853036738c22/crates/ui-egui/src/dialogs/camera_raw_ui.rs#L1-L20) 及其依赖 [craft-libs 的面板定义](https://github.com/storytold/craft-libs/blob/b0b8826f6da9b8b908cc181bb6791ded6c9d4470/crates/imaging/src/ui/raw_develop/controls.rs#L334-L367)与[显影设置](https://github.com/storytold/craft-libs/blob/b0b8826f6da9b8b908cc181bb6791ded6c9d4470/crates/develop/src/camera_raw/types.rs#L35-L92)。链接固定到核对的源码提交。

《赴光》用 JavaScript 和 WebAssembly 处理已解码的 8 位底图。去雾、锐化、降噪和色彩调整采用浏览器端算法，处理顺序、数值范围与精度可能不同。不能用同名滑块的数值直接还原其他软件的 RAW 显影结果。

## 机身与光学

十台相机为教学建模。各机型的真机、厂商及拆机参考资料可在「结构」中查看。398 项部件按教学需要分组，拆解顺序与间距经过简化。备用视图的 864 帧 WebP 均由同一批模型渲染。各相机名称和商标归相应权利人所有。

## 声音

《光隙》以三味线起奏，长笛、竖琴、钢琴与大提琴接入。各乐器单音经过裁切、滤波、重采样、移调和立体声混音。机械操作音经过选段、滤波、单声道转换、淡入淡出与电平调整。

| 素材 | 原作者与来源 | 许可 |
| --- | --- | --- |
| 三味线 | Frank Wen，FluidR3 GM，由 gleitz 渲染为 [MIDI.js Soundfonts](https://github.com/gleitz/midi-js-soundfonts/tree/gh-pages/FluidR3_GM) | [CC BY 3.0 US](https://creativecommons.org/licenses/by/3.0/us/) |
| Steinway B 钢琴 | Versilian Studios LLC，[VCSL](https://github.com/sgossner/VCSL) | CC0 1.0 |
| 大提琴、长笛、竖琴、棘轮 | Sam Gossner、Simon Dalzell 与贡献者，[VSCO 2 Community Edition](https://github.com/sgossner/VSCO-2-CE) | CC0 1.0 |
| 机械开关 | © 2015 Oculus VR, LLC，[Oculus Audio Pack 01](https://github.com/facebookincubator/Meta-open-sound/tree/main/corpora/oculus-audio-pack) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

## 字体、标志与程序

- 红白标志和加载动画改自 Lucide 的 Aperture 图标，保留 Lucide 贡献者（ISC）与原 Feather 图标作者 Cole Bemis（MIT）的署名。
- 正文使用 Adobe 思源宋体可变字体的字符子集（SIL Open Font License 1.1）。刻度和数字调用设备上的等宽字体。
- Three.js 和 Arseny Kapoulkine 的 meshoptimizer 用于三维展示。Arjun Barrett 的 fflate 提供备用解压路径。三者均采用 MIT 许可。

[随站许可文本](public/notices.txt) 收录图标、声音、字体与第三方程序的详细署名、原始采样名和许可。此处的第三方许可分别适用于各自素材，未为整个项目另行指定统一开源许可。
