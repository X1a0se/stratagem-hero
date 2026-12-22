# 战略配备英雄 / STRATAGEM HERO

手机端离线战备输入训练器。操作方式、音效与基础交互来自
[HDWearStrategy](https://github.com/lihaoyuan114/HDWearStrategy)，战备名称、图标与初始数据来自
[HD2-Stratagem-Hero-Mobile](https://github.com/ILCNa/HD2-Stratagem-Hero-Mobile)。经典模式与
效果模式按 [StratagemHero_Effect](https://github.com/bocai-bca/StratagemHero_Effect) 的 Godot 实现
重写规则、时长与计分；战略配备名称与呼叫代码参照
[Helldivers Wiki](https://helldivers.wiki.gg/zh/wiki/%E6%88%98%E7%95%A5%E9%85%8D%E5%A4%87) 校正并同步至 1.3 版，
共 120 条。原生 Android Canvas 实现，不依赖 WebView / Capacitor，可完全离线游玩。

## 界面

<table>
  <tr>
    <td align="center" width="170"><img src="tools/screenshot/app/shots/01-menu.png" width="170" alt="主菜单"><br><sub>主菜单：经典 / 效果 / 自由呼叫</sub></td>
    <td align="center" width="170"><img src="tools/screenshot/app/shots/04-classic.png" width="170" alt="经典模式"><br><sub>经典模式</sub></td>
    <td align="center" width="170"><img src="tools/screenshot/app/shots/05-effect-none.png" width="170" alt="效果模式"><br><sub>效果模式</sub></td>
  </tr>
  <tr>
    <td align="center" width="170"><img src="tools/screenshot/app/shots/05-effect-multilines.png" width="170" alt="多行模式"><br><sub>多行模式</sub></td>
    <td align="center" width="170"><img src="tools/screenshot/app/shots/06-catalog.png" width="170" alt="战备图鉴"><br><sub>战备图鉴（120 条）</sub></td>
    <td align="center" width="170"><img src="tools/screenshot/app/shots/12-pause.png" width="170" alt="暂停"><br><sub>暂停与设置</sub></td>
  </tr>
</table>

<details>
<summary>更多截图：横屏、长屏与挖孔屏适配</summary>

<table>
  <tr>
    <td align="center"><img src="tools/screenshot/app/shots/20-landscape-menu.png" width="360" alt="横屏主菜单"><br><sub>横屏主菜单</sub></td>
    <td align="center"><img src="tools/screenshot/app/shots/23-landscape-greatwall.png" width="360" alt="横屏长城模式"><br><sub>横屏长城模式</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="tools/screenshot/app/shots/53-tall-classic.png" width="170" alt="长屏经典模式"><br><sub>20:9 长屏</sub></td>
    <td align="center"><img src="tools/screenshot/app/shots/61-cutout-landscape-menu.png" width="360" alt="挖孔屏横屏"><br><sub>挖孔屏横屏安全区</sub></td>
  </tr>
</table>

全部 80 余张截图（含短屏、平板、安全区与各模式细节）见 [`tools/screenshot/app/shots/`](tools/screenshot/app/shots)。

</details>

## 安装

APK：`dist/StratagemHero-1.3.apk`（约 7.9 MB，Android 8.0+，minSdk 26，targetSdk 34），
也可以直接从 [Releases](https://github.com/X1a0se/stratagem-hero/releases) 下载。

```bash
adb install -r dist/StratagemHero-1.3.apk
```

也可以把 APK 传到手机后点击安装，需要允许“安装未知应用”。当前包使用本地调试证书签名
（`sign/debug.keystore`），可直接侧载；若要上架应用商店，请换成自己的发布证书重新签名。
从 1.0 升级会保留最高分设置，但旧版的“标准演练 / 英雄回合”记录不再显示。

## 游戏模式

主菜单有三个页签：经典模式、效果模式、自由呼叫。经典与效果的规则、初始时间、回复速度和结算
方式均按 StratagemHero_Effect 复刻；效果模式还可在开局前开启“一错即死”。

### 经典模式

每回合从 15 秒开始，第 N 回合的实际上限为 `15 / N^0.3` 秒；目标数为
`clamp(int((N+4)/1.3), 3, 30)`，即第 1 回合 3 个、第 2 回合 4 个、第 3 回合 5 个，之后逐渐增加，
最多 30 个。回合一开始就装填第一个目标，没有额外的准备页。

- 每完成一个目标，立刻按该战备的箭头数 × 5 加分。
- 完成目标后时间向本回合上限回复，每次回复 `2.5 / sqrt(N)` 秒；只有未满上限时才会回复。
- 一回合的目标全部完成时，先额外 +2.5 秒，再结算本回合：
  - 箭头奖励：本回合完成的箭头总数 × 5；
  - 时间奖励：`int(剩余时间 / 上限 × 100)` 分，剩余时间可以超过上限，因此可能高于 100；
  - 完美奖励：本回合没有按错时 +100 分。
- 按错只清空当前目标的输入进度，并在 0.4 秒内拒绝输入；不扣时间也不扣分，但会失去本回合的
  完美奖励。屏幕边缘的红色闪烁就是这个 0.4 秒的提示。
- 结算画面停留 3.5 秒，下一回合准备 1.25 秒；倒计时归零时本局结束。
- 最高分记录键为 `classic`。

### 效果模式

开局前进入效果设置页：选择五种效果之一，可开关“一错即死”，再开始 3 秒倒计时。
无特殊效果、默写和多行从第 1 回合开始，回合上限按 `8 / N^0.15` 秒递减，每完成一行时间按
`4 / sqrt(N)` 向本回合上限回复（默写 ×6）。这些模式回合结束时结算时间奖励
`int(剩余时间 / 上限 × 10)` 与完美奖励（本回合箭头数），随后休息 4.3 秒进入下一回合。长城固定
15 秒、终端固定 20 秒，二者没有回合，按各自规则回复时间。按错会按模式清空当前行（多行只清
该行，长城不清进度），并在 0.6 秒保护期内不重复扣时。

| 效果 | 初始时间 / 第 1 回合 | 回合目标数 | 特点 |
| --- | --- | --- | --- |
| 无特殊效果 | 8 秒 | `clamp(int(N×0.5)+2, 3, 16)` = 3 | 单行战备，显示完整箭头 |
| 默写模式 | 48 秒（8 秒 × 6） | 3 | 隐藏未输入部分的箭头，回复速度与时间上限都 ×6 |
| 多行模式 | 8 秒 | `clamp(int(N×0.5)+2, 8, 28)` = 8 | 4 条战线共享牌堆 |
| 长城模式 | 15 秒 | 无回合 | 连续 8 个方向，按错不清进度 |
| 终端模式 | 20 秒 | 无回合 | 模拟终端长序列，逐行加长 |

具体规则：

- **无特殊效果**：单行战备；完成一行加该行箭头数，时间向 `8 / N^0.15` 回复。按错扣 0.3 秒
  （保护期结束后才生效），清空当前行。
- **默写模式**：与无特殊效果相同，但只显示当前已输入部分的箭头，未输入部分留空；时间上限与
  回复量乘以 6、按错惩罚乘以 5，所以第 1 回合有 48 秒、按错扣 1.5 秒。
- **多行模式**：屏幕同时有 4 条战线，每条战线各取一个战备，共用剩余牌堆。完成一条战线会加分、
  回复时间并从牌堆补位；牌堆为空且 4 条战线全部完成时本回合结束。输入会优先送入已经开始输入
  的战线；若同一拍只有错误行，才扣 0.3 秒并失去完美，任一战线正确则不扣全局时间。
- **长城模式**：屏幕一次显示 8 个方向，只能从最左侧未输入的箭头开始。正确后该箭头消失并在末尾
  补一个随机方向，完成箭头数 +1，时间按 `(1 / max(1, 完成数^0.8)) × 15` 向 15 秒回复；按错只
  闪烁并扣 0.75 秒，不会清空已完成的进度。没有回合，时间归零即结束，结算显示完成箭头、坚持
  时间与速度。
- **终端模式**：屏幕显示一条终端序列，第 n 行长度为
  `clamp(int(log(n)×1.5)+5, 5, 12)`，即 5、6、7……逐行变长。完整输入一行加该行箭头数，时间向
  `15 × clamp(1.5/(已完成行数+1), 0, 1)` 回复；按错清空当前行并扣 0.75 秒。没有回合，时间归零
  即结束，结算显示通过行数、完成箭头与速度。
- **一错即死**：效果模式的附加开关，任意一次按错立即结束本局；时间惩罚规则仍然生效，只是通常
  已经不需要了。开启后与同一种效果共用最高分记录，记录键为
  `effect_none` / `effect_dictation` / `effect_greatwall` / `effect_multilines` /
  `effect_terminal`。
- 效果模式的结算页显示所选效果名、最终得分、回合或行数、完成箭头、速度与历史最高；长城和终端
  不显示回合。

### 自由呼叫

无计时、无分数。完整输入某个战备的代码即完成呼叫；输入前缀会实时显示剩余匹配数与候选战备。
从主菜单选择自由呼叫会先进入图鉴，查看全部 120 条战备代码；图鉴右上角的“盲呼”或详情页的
“开始盲呼”会进入自由呼叫。完成呼叫后卡片揭示 2.6 秒并短暂锁定输入，避免连按误触。

## 声音

- 背景音乐（`hero_loop`）通过独立 `MediaPlayer` 循环播放（避免超过 Android `SoundPool` 1 MB
  解码缓存上限被输入音效挤掉），在倒计时结束进入游戏时开始并跨回合持续；暂停、打开图鉴、
  切到后台、退出任务或结算时暂停或停止，继续游戏时从暂停处恢复。经典、效果与自由呼叫共用同一套循环。
- 每成功完成一条战备，都会先播放成功音，再播放该战备对应的 Mission Control 呼叫语音：
  支援武器、背包装备、哨戒炮、防御工事、载具/外骨骼、飞鹰与轨道火力等按类型分组；
  重新补给、增援、SOS、飞鹰重新武装、地狱火炸弹与任务目标另有专用语音。每组有 1–4 条
  随机变体，避免连续重复，并在新语音触发前结束上一条语音以避免叠音。
- 清空经典模式一回合或效果模式一轮时追加通关音；时间耗尽或一错即死时播放失败音。
  效果模式的长城与终端是逐符号/逐行输入，不对应具体战备，因此不播放呼叫语音，只保留
  常规输入、成功与失败音效。
- 设置中的“语音播报”独立于“音效 / 触感”开关；关闭音效会同时停止背景音乐，重新开启后
  在游玩界面恢复。
- 设置页可分别拖动“背景音乐”和“语音音量”滑杆，范围 0%–200%，按轨道位置取整并立即保存。
  100% 保持 1.2 之前的响度，200% 为两倍：语音资源在打包前统一做了 +6.02 dB 预增益，播放
  基准相应降到 0.45，因此 100% 不会变响，而 200% 能真正达到两倍。
- 通关音有 A、B 两条，播放器会记住上一条并强制交替，连续两回合不会重复同一首；同时把
  SoundPool 并发数提高到 10，并让通关音以更高优先级播放，避免它被连发的输入音效挤掉。

## 横屏与安全区

- 跟随系统自动旋转，不提供手动方向锁定；竖屏和横屏都有完整布局。
- 竖屏以 450 × 760 设计单位等比缩放并居中；横屏以 1280 × 520 设计单位缩放，舞台在左、
  四向圆盘在右。更高或更宽的屏幕会保留更多留白，不会拉伸变形。设置页在横屏会按可用高度
  压缩行高，五组开关/滑杆、三行提示与返回按钮始终分开排列，短横屏也不会重叠。
- 全面屏与刘海屏读取左、上、右、下四边安全区，菜单、游戏、结算、图鉴和设置都不会进入挖孔
  或圆角区域。
- 游玩中旋转屏幕会自动暂停并弹出战术暂停；倒计时页旋转不会暂停，倒计时会继续走。

## 操作

- 底部四向圆盘在按下的瞬间就输入，不必等手指抬起；圆盘以外的地方也可以滑动。关闭“四向键盘”
  后圆盘隐藏，改成全屏滑动，卡片自动放大。
- 滑动一笔只输入一个方向。横向位移超过约 16 个设计单位、纵向超过约 24 个单位即触发；抬手时
  改用略低的 12 / 20 阈值补一次，所以快速一甩也能被接住。斜向滑动按主轴判定，不会作废。
- 圆盘上的扇区在按下时亮起，正确输入后会短暂高亮，方向残影 0.45 秒内淡出。
- 顶部左侧喇叭快速开关音效与触感，右侧齿轮进入设置，右上角问号进入作战手册；顶部中央按钮暂停。
- 暂停菜单可继续、重新开始、进入设置或退出任务。系统返回键或返回手势优先回到上一界面；如果
  返回手势抢走了一次滑动，会按滑动方向补上一次输入。

## 数据与素材

- 120 条战备：其中 105 条的名称、中文名、分类、呼叫代码与图标资源名来自
  HD2-Stratagem-Hero-Mobile；另外 15 条（如“飞鹰”掠过、40-K 热熔枪、DI-2 破盾器、BOM-30 石焚器、
  勘探钻机等）来自 Helldivers Wiki（同步《沙漠军团士兵》新增战备，并移除曾误入战备表且与“运送超级固态硬盘”重码的机器人任务词条“占领工业联合体”）。
  15 条补充战备中，6 条使用社区图标集的专属图标，2 条（含水层钻机、启动E-711提取钻机）共用 Wiki
  的钻头图标，战术摄像机、轨道彩纸秀、DI-2 破盾器与 BOM-30 石焚器使用转换自 Wiki SVG 的专属图标；
  其余：“飞鹰”掠过复用“飞鹰”空袭图标，便携式通信中继站与运送超级固态硬盘沿用 Wiki 的官方 fallback 图标。
- 全部中文名称与呼叫代码按 Helldivers Wiki 中文版（2026-12-22 快照）校正，包括“重新补给”、
  “S.O.S.求救信标”、“飞鹰”110MM火箭巢等写法；英文名称按英文版校正。
- Wiki 文本以 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 提供；
  本项目的战备名称与代码取自其中，五个补充图标转换自 Wiki 托管的战备图标 SVG，
  游戏美术版权仍归 Arrowhead / Sony。本项目保持非商业、非官方性质。
- 基础 105 个 VectorDrawable 图标与 6 个补充图标来自社区维护的 Helldivers 2 战备图标集；
  另有 5 个补充图标（钻头、战术摄像机、轨道彩纸秀、DI-2 破盾器、BOM-30 石焚器）转换自 Helldivers Wiki 的战备图标 SVG。
  基础 29 个 OGG（12 个界面/回合音效与 17 条基础语音）与 1.0 的播放逻辑来自
  HDWearStrategy（MIT）。
  新增 48 条语音下载自社区整理的
  [aido727/HD2-buttons-soundboard-app](https://github.com/aido727/HD2-buttons-soundboard-app)
  （`public/audio/voices`），语音命名与分组参考
  [BubbleDuckyBro/helldivers-2-stratagem-hero-audio-files](https://github.com/BubbleDuckyBro/helldivers-2-stratagem-hero-audio-files)。
  当前共 77 个 OGG：12 个非语音音效与 65 条语音。
- 65 条语音在发布前由 `tools/apply_voice_gain.py` 统一做 +6.02 dB 预增益，使用 libvorbis
  q10 编码并以 0.891 峰值限幅，原始文件保存在 `build/voice-original/`。该脚本不是 APK
  构建的一部分；`app/res/raw` 中已经是处理后的版本。
- 《Helldivers 2》及其相关名称、图标、音频版权归 Arrowhead Game Studios / Sony Interactive
  Entertainment 所有。本项目是非官方、非商业的粉丝作品。

## 构建

需要 JDK 17+、Android SDK Platform 34、Build-Tools 34.0.0（或 35.0.0）。本机工具链路径见
`tools/build_apk.sh` 顶部的默认值，可用 `JAVA_HOME` / `ANDROID_HOME` 覆盖：

```bash
JAVA_HOME="/path/to/jdk17" ANDROID_HOME="/path/to/android-sdk" bash tools/build_apk.sh
```

脚本流程：aapt2 编译/链接资源 → javac（Java 8 字节码）→ D8 → 把 classes.dex 写回 APK →
zipalign → apksigner。生成 `dist/StratagemHero-1.3.apk`（versionCode 4、versionName 1.3）并自动
验证签名。

## 测试

纯 JVM 规则测试（164 项检查，覆盖目录完整性与零重码校验、图标映射、语音映射、音量映射、通关音交替、经典模式、五种效果、多行无误闪、一错即死与自由呼叫前缀匹配）：

```bash
JDK="/path/to/jdk17"
"$JDK/bin/javac" -encoding UTF-8 -d build/logictest \
  app/src/com/stratagemhero/mobile/{Direction,Stratagem,GameSession,HeroSession,StratagemCatalog,ClassicSession,EffectMode,EffectSession,RoundCompletePicker,VoiceCue,AudioGain}.java \
  test/LogicTest.java
"$JDK/bin/java" -cp build/logictest com.stratagemhero.mobile.LogicTest
```

Robolectric（触控、设置页、Android 8/14 启动冒烟、横竖屏与切角截图）：

```bash
cd tools/screenshot
gradle :app:testDebugUnitTest       # 需要 gradle 8.7+ 与 JDK 17+；也可使用 Android Studio
```

已通过的检查：规则测试 164 项；13 组手势/流程与回归测试（经典完成与暂停、暂停退出/重开保留最高分、滑动阈值、单笔一方向、
按下即输入、边缘滑动手势恢复、关闭圆盘、效果设置持久化、设置开关、音量滑杆持久化、图鉴底栏防穿透、横屏布局、游玩中旋转自动暂停）；
全部 120 个战备 VectorDrawable 加载与渲染测试；API 26 与 API 34 的 Activity 启动；
6 组 Robolectric 截图共 68 张，覆盖竖屏、横屏、短横屏、高竖屏、四边切角与全部 15 条补充战备图标详情。

## 已知限制

- 开发环境没有真机或 Android 模拟器，因此背景音乐、通关音与 65 条呼叫语音的实际播放、
  混音、两倍音量下的失真和触感强度未在硬件上试听；只验证了 OGG 容器头、资源打包、APK
  签名与规则/映射测试，交互与布局通过 Robolectric 测试和截图验证。不同厂商手势导航和
  自动旋转的最终表现也未在硬件上验证。
- 竖屏按 450 × 760、横屏按 1280 × 520 设计单位适配，手机与常见平板可用；超宽或超矮屏幕会保留
  留白，未做平板专属分栏。
- 效果模式的高分记录按“效果类型”分别保存，“一错即死”与同效果共用一条记录。原版要求至少启用
  16 个战备才记录最高分；本应用固定 120 个全开，因此恒满足该条件。
- 105 条基础战备数据截至 HD2-Stratagem-Hero-Mobile 2026-07-09 的快照；名称/代码与 15 条补充
  战备取自 Helldivers Wiki 2026-12-22 的快照，后续游戏更新可能需要重新同步。

## 目录

```
app/src/com/stratagemhero/mobile/   游戏源码
  GameView.java                     全部界面、绘制、触摸与横竖屏布局
  ClassicSession.java               经典模式规则
  EffectSession.java                效果模式五种规则与一错即死
  EffectMode.java                   效果模式枚举、名称与记录键
  GameSession.java                  自由呼叫规则
  HeroSession.java                  旧版英雄回合规则（1.2 已不接入，保留文件）
  StratagemCatalog.java             120 条战备目录
  SoundHaptics.java                 音效、背景音乐、语音与触感
  VoiceCue.java                     战备到语音组的映射
  AudioGain.java                    音量百分比与播放基准
  RoundCompletePicker.java          通关音 A/B 交替
app/res/drawable/                   116 个战备 VectorDrawable + 启动图标
app/res/raw/                        77 个 OGG（12 个音效 + 65 条语音）
data/                               战备原始数据、wiki 校正与合并后的目录
test/                               规则、触控、图标、启动冒烟与截图测试
tools/build_apk.sh                  命令行构建脚本
tools/build_catalog.py              合并战备目录并生成 StratagemCatalog.java
tools/apply_voice_gain.py           语音预增益（一次性处理，不参与构建）
dist/StratagemHero-1.3.apk          可安装 APK
```
