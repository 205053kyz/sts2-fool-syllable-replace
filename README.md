<div align="center">

# 愚者音效和卡牌替换 / Fool Syllable Replace

**《杀戮尖塔 2》（Slay the Spire 2）纯视听哈基米化 Mod — 开箱即用发行版**

[![Mod Version](https://img.shields.io/badge/Version-v1.7.0-d4a442?style=flat-square)](../../releases)
[![STS2 Version](https://img.shields.io/badge/Slay%20the%20Spire%202-v0.115.0-2d6a4f?style=flat-square)](#安装与使用指南)
[![Prerequisite](https://img.shields.io/badge/Requires-STS2--RitsuLib%20%E2%89%A5%200.6.15-457b9d?style=flat-square)](https://steamcommunity.com/sharedfiles/filedetails/?id=3747602295)
[![Cosmetic Only](https://img.shields.io/badge/Affects%20Gameplay-false-6c757d?style=flat-square)](#核心功能详解)
[![Steam Workshop](https://img.shields.io/badge/Steam%20Workshop-3843957561-1b2838?style=flat-square&logo=steam)](https://steamcommunity.com/sharedfiles/filedetails/?id=3843957561)

<img src="assets/preview.png" alt="Fool Syllable Replace Preview" width="420" />

[简体中文说明](#-简体中文文档) · [English Documentation](#-english-documentation) · [更新日志 / Changelog](CHANGELOG.md)

</div>

---

> [!IMPORTANT]
> **v1.7.0 里程碑突破性更新**：这可能是本 Mod 最具突破性的一次更新，对哈基米 Mod 意义重大！现已内置 **游戏内哈基米音乐库（「获取更多哈基米音乐」）**，无需安装 `ffmpeg` 等任何外置工具，即可在游戏内实时检索 **哈基站（哈基哈米社区曲库）** 并一键下载高品质 MP3 到专属 `music/` 目录，支持当场试听与管理、免重启即时生效！

---

## 🇨🇳 简体中文文档

### 一、仓库目录结构

本仓库为**开箱即用的发行版仓库**，仅保留运行本 Mod 所需的完整成品与说明文档，结构清晰、拿来即用：

```text
sts2-fool-syllable-replace/
├── README.md                              # 项目中英双语总说明与使用手册
├── CHANGELOG.md                           # 版本更新日志
├── assets/
│   └── preview.png                        # 封面预览图
└── FoolSyllableReplace/                   # ★ Mod 本体目录（直接整体复制到游戏 mods/ 目录）
    ├── fool_syllable_replace.dll          # 预编译 Mod 主程序（v1.7.0，适配 STS2 v0.115.0）
    ├── manifest.json                      # Mod 元数据与前置依赖声明
    ├── preview.png                        # 游戏内模组列表预览图
    ├── README.md                          # 随包附带速查文档
    ├── audio/                             # 33 个自制音效素材（哈/基/米单音律 + 各类卡牌/事件音效）
    └── music/                             # 8 首内置经典哈基米音乐（.mp3）+ 曲目放入说明
        └── README.md
```

---

### 二、安装与使用指南

#### 前置要求（必需）
- 游戏版本：**Slay the Spire 2 `v0.115.0`**
- 前置依赖：**[RitsuLib (`STS2-RitsuLib`)](https://steamcommunity.com/sharedfiles/filedetails/?id=3747602295) ≥ `0.6.15`**（本 Mod 设置界面依赖 RitsuLib；未安装时游戏可能拒绝加载本 Mod）。

#### 安装方式（三选一）

- **方式一：Steam 创意工坊一键订阅（最推荐）**  
  直接订阅 [Steam 创意工坊页面 (#3843957561)](https://steamcommunity.com/sharedfiles/filedetails/?id=3843957561) 与前置 [RitsuLib (#3747602295)](https://steamcommunity.com/sharedfiles/filedetails/?id=3747602295)，启动游戏勾选即可。

- **方式二：从 GitHub Releases 下载免解压折腾包**  
  1. 前往本仓库右侧 **[Releases](../../releases)** 页面，下载最新的 `FoolSyllableReplace-v1.7.0.zip`。
  2. 解压得到 `FoolSyllableReplace` 文件夹，将其完整复制到杀戮尖塔 2 安装目录下的 `mods` 文件夹中：
     ```text
     <Steam安装目录>\steamapps\common\Slay the Spire 2\mods\FoolSyllableReplace\
     ```
  3. 确认最终目录层级正确：`<游戏目录>\mods\FoolSyllableReplace\manifest.json` 必须直接位于该层（**不要**多套一层嵌套文件夹）。

- **方式三：直接下载本仓库 ZIP**  
  点击仓库右上角 `Code` → `Download ZIP`，解压后只把里面的 `FoolSyllableReplace` 文件夹复制到游戏 `mods\` 目录即可。

> [!WARNING]
> 若你同时订阅了 Steam 创意工坊版与手动安装了本地版，请在游戏内「模组」列表中**只勾选其中一个版本**，避免同 ID 冲突。

---

### 三、核心功能详解

#### 1. 愚者三音律改名与语音替换（简体中文）
精准按白名单挂钩本地化模板，**绝不误伤任何剧情与对话文本**：

| 原音律 | 替换为 | 覆盖范围 | 默认音效 | 内置可选素材 |
|---|---|---|---|---|
| 哇 (`WAH`) | **哈** | 19 张音律牌 + 调音 / 歌之道 / 暴力和弦 + 4 个战斗能力状态栏 + 旋律悬浮提示 + `BOTTLED_SONG` / `OCARINA` | `哈1.wav` | `哈1.wav` ~ `哈5.wav` |
| 啾 (`CHO`) | **基** | 同上 | `基1.wav` | `基1.wav` ~ `基8.wav` |
| 叽 (`KI`) | **米** | 同上 | `米1.wav` | `米1.wav` ~ `米8.wav` |

#### 2. 卡牌音效替换与特殊机制
所有卡牌与事件音效行均可在设置页下拉框中**自由互选 `audio/` 目录下的全部非音律音效**（例如把「三种音律集齐」改成曼波），并可逐项单独开关：

| 卡牌 / 事件 | 内部 ID | 默认绑定音效 | 行为说明 |
|---|---|---|---|
| 神话形态 | `MYTHIC_FORM` | `奶龙大笑.wav` | 打出时静音原版 |
| 基米（啾 叽） | `CHO_KI` | `基米1.wav` | 打出时静音原版；**配有独立音量滑块（默认 50% 防爆音惊吓）** |
| 刻薄 | `VITRIOL` | `你哈牛魔啊我啊米诺斯.wav` | 打出时静音原版 |
| 乐观 | `OPTIMISM` | `哦马吉里曼波.wav` | 打出时静音原版 |
| 喜悦之拳 | `PUNCH_OF_JOY` | `曼波（可爱.wav` | 打出时静音原版 |
| 傻瓜 | `SIMPLETON` | `思古目开诶次炯比哦.wav` | 打出时静音原版 |
| 悲伤（入堆触发） | `SADNESS` | `wow.wav` | 叠加提示音；若当前正在结算替换式卡牌则自动避让不叠播 |
| 喜悦 | `JOY` | `帝皇私人笑声.wav` | 打出时静音原版（另附 `东海帝皇唐笑.wav`） |
| 三种音律集齐 | `MELODY_TRIO` | `哦耶~.wav` | 同回合集齐三音律触发；完整适配 `v0.115.0` 回合内旋律重置与多次集齐 |
| 曲中意连播 | `MOTIF` | `哈 → 基 → 米` 连播 | 持有曲中意能力时，打出任意旋律牌的音效覆盖为完整连续的「哈→基→米」（纯音效，不改牌效） |

#### 3. 游戏内哈基米音乐库（「获取更多哈基米音乐」）
彻底告别曲库太少不够听的烦恼：
1. 进入游戏 → 模组 → **「Mod设置 (RitsuLib)」** → **「愚者音效和卡牌替换」** → 滚至「背景音乐替换」分区 → 点击 **「获取更多哈基米音乐」**。
2. 在弹出的暗金风格曲库窗口中，你可以：
   - **实时检索哈基站（哈基哈米社区曲库）**：按歌名、原曲、UP 主、风格搜索；
   - **多种榜单浏览**：支持「热门播放排行」「最新发布」「综合评分排行」「随机逛逛」与快捷热门标签；
   - **B 站 BV 号直下**：直接在搜索框粘贴任意 B 站 `BV` 号或视频链接即可直连解析下载；
   - **零依赖一键转码 MP3**：Windows 10/11 自动调用系统原生媒体转码器无窗口静默输出高品质 `.mp3` 到 `music/` 目录（Linux/macOS 若环境存在 `ffmpeg` 亦自动回落兼容）；
   - **当场试听与管理**：下载完毕即可在窗内点击 **▶ 试听 / ■ 停止 / 删除**，**无需重启游戏**，局内播放器与设置下拉框立即同步新曲目！

#### 4. 局内迷你哈基米音乐播放器 & 战斗 BGM 替换
- **局内迷你播放器**：对局中默认收起为右上角顶部栏下方的极小暗金音符胶囊（`♪`），绝不遮挡卡牌、菜单或抢占快捷键；点击向左展开 **随机 / 停止 / 下拉选歌**，默认跨战斗自动洗牌联播，按住胶囊可自由拖动到任意位置（可在设置页关闭）。
- **卡牌触发**：保留 **摇篮曲（`LULLABY`）** 与 **失落鲁特琴（`LOST_LUTE`）** 单场战斗首次触发（不会打断玩家手动播放）。
- **纯净混音与 Mod 兼容**：仅覆盖原版 BGM、完整保留全部音效与环境音；实时跟随游戏主音量与 BGM 音量滑块；已专门适配 **`More Fool Animations`（更多愚者动画）**，防止打出休止符等动画后漏放原版 BGM。
- **内置 8 首经典曲目**（位于 `FoolSyllableReplace/music/`）：
  - `蓝莲哈.mp3`
  - `move your body（哈基米版本）.mp3`
  - `哈基米摇篮曲.mp3`
  - `夜曲.mp3`
  - `星基穿越.mp3`
  - `I Really Want to Stay at Your House（哈基米）.mp3`
  - `Y.M.C.A（哈基米）.mp3`
  - `把基米拼好给你.mp3`

#### 5. 双语设置界面与配置路径
- 设置页顶部提供 **Language / 语言** 下拉框（`Simple Chinese` / `English`，默认 `Simple Chinese`），切换后设置页、游戏内音乐库弹窗与局内迷你播放器**即时同步刷新**。
- 玩家配置自动持久化保存在：
  ```text
  %APPDATA%\SlayTheSpire2\fool_syllable_replace\settings.json
  ```

---

### 四、自定义替换音效与音乐教程

- **新增 / 替换背景音乐**：
  - 点击设置页 **「打开音乐文件夹」**，直接增删 `.mp3` / `.ogg` / `.wav` 文件即可，**无需重启游戏**。
  - 也支持放入用户数据目录 `%APPDATA%\SlayTheSpire2\fool_syllable_replace\music\`（两处目录会自动合并扫描）。
- **新增 / 替换音效**：
  - 放入 `FoolSyllableReplace/audio/` 目录（支持 `.wav` / `.ogg` / `.mp3`）。
  - 命名规则：以 `哈` / `基` / `米` 开头且后面只跟数字的文件（如 `哈6.wav`）会自动进入对应音律下拉框；其余任意文件名会自动进入所有卡牌/事件音效下拉框。
  - > [!TIP]
    > 若自备 `.wav` 文件，请确保编码为 **16-bit PCM**（Godot 的 `AudioStreamWav` 无法直接解码 32-bit Float WAV）。

---

### 五、常见问题（FAQ）

<details>
<summary><b>Q1：进入游戏后模组列表提示依赖缺失或无法加载？</b></summary>

请先确认已安装并启用 **RitsuLib (`STS2-RitsuLib` ≥ `0.6.15`)**，且游戏版本为 **Slay the Spire 2 `v0.115.0`**。如果刚经历游戏大版本更新，请确认 RitsuLib 也已更新至对应兼容版本。
</details>

<details>
<summary><b>Q2：点击「获取更多哈基米音乐」加载曲库失败怎么办？</b></summary>

曲库检索接口连接自哈基站（Notion 公开库），若当前网络直连较慢或受限，请检查系统代理设置；此外你也可以直接在搜索框**粘贴任意 B 站 BV 号或视频链接**，本 Mod 会优先直连 B 站解析音轨，即使曲库暂不可达也能直接下载！
</details>

<details>
<summary><b>Q3：下载歌曲时卡住或转码失败？</b></summary>

- Windows 10/11 正常环境下无需安装任何外部工具（使用系统自带 WinRT 媒体组件静默转码）；
- 若使用精简版 Windows / Windows Server / Steam Deck / Linux，请安装 `ffmpeg` 并加入系统 `PATH`，下载器会自动回落使用 `ffmpeg` 完成转码。
</details>

<details>
<summary><b>Q4：会影响联机、成就或游戏平衡吗？</b></summary>

不会。`manifest.json` 中 `affects_gameplay = false`，本 Mod 不修改任何数值、卡牌逻辑或存档结构，属于纯客户端视听表现 Mod。
</details>

---

### 六、歌曲来源声明、免责声明与致谢

- **歌曲来源声明**：本 Mod 内置曲目及游戏内「获取更多哈基米音乐」功能检索、下载的歌曲均来源于 **哈基站（哈基哈米社区曲库 / hajihami.com，contact: pinkillqaq, asaxinw@gmail.com）** 及各二创作者公开作品。
- **版权与免责声明**：本仓库包含的所有音效与音乐素材均来自公开网络与社区二创，**仅供个人非商业学习与娱乐使用，严禁任何形式的商业用途**。请尊重每一位创作者的劳动成果；如果您是权利人并认为其中任何内容侵犯了您的合法权益，请通过 GitHub Issue 或 Steam 创意工坊联系本 Mod 作者，核实后将**第一时间删除处理**。
- **制作致谢**：感谢所有订阅、反馈与支持本 Mod 的玩家！特别声明：**氖基米（Gemini Neon）** 参与了此 Mod 的制作。

---

## 🇺🇸 English Documentation

### Overview
**Fool Syllable Replace** (`fool_syllable_replace` **v1.7.0**) is a purely cosmetic audio & Chinese localization mod for **Slay the Spire 2 (`v0.115.0`)**.

- **Mandatory Dependency**: [RitsuLib (`STS2-RitsuLib`)](https://steamcommunity.com/sharedfiles/filedetails/?id=3747602295) `>= 0.6.15`
- **Steam Workshop**: [Workshop Item #3843957561](https://steamcommunity.com/sharedfiles/filedetails/?id=3843957561)
- **Gameplay Impact**: `affects_gameplay = false` (zero balance or save-file modifications)

### Repository Structure
This repository distributes the **ready-to-use mod package** (no compilation required):
- `FoolSyllableReplace/` — Copy this entire folder straight into `<Slay the Spire 2>/mods/`.
  - `fool_syllable_replace.dll` — Prebuilt v1.7.0 mod assembly for STS2 `v0.115.0`.
  - `manifest.json` — Mod manifest & dependency metadata.
  - `audio/` — 33 custom `.wav` SFX clips (Fool melodies + card & event cues).
  - `music/` — 8 built-in classic Hakimi `.mp3` tracks + bilingual instructions.

### Installation
1. Subscribe to / install **RitsuLib (`STS2-RitsuLib` ≥ `0.6.15`)**.
2. Download `FoolSyllableReplace-v1.7.0.zip` from **[Releases](../../releases)** (or copy `FoolSyllableReplace/` from this repo) into:
   ```text
   <Steam>/steamapps/common/Slay the Spire 2/mods/FoolSyllableReplace/
   ```
3. Launch the game, enable both **RitsuLib** and **Fool Syllable Replace** in the Mods menu, and open **Mod Settings (RitsuLib) → Fool Syllable Replace**.
4. Switch the top **Language / 语言** dropdown from `Simple Chinese` to `English` for an instant full-English settings & player UI.

### Highlights
- **In-Game Hakimi Music Library (v1.7.0 Landmark Feature)**: Click **Get More Hakimi Music** in settings to browse & search the **Hajihami Station (`hajihami.com`)** community catalog live inside Slay the Spire 2 (Most Played / Latest / Top Rated / Random, keyword search, or direct Bilibili BV ID paste), download & transcode high-quality `.mp3` tracks directly into `music/` with **zero external tools required on Windows 10/11** (`ffmpeg` fallback on Linux/macOS), preview/delete tracks on the spot, and hot-reload with no restart.
- **In-Run Mini Music Player**: Compact collapsible gold pill tucked under the top-right bar (`Shuffle` / `Stop` / `Track Picker`, continuous cross-combat auto-shuffle, draggable, toggleable).
- **Custom Fool SFX & Motif Combo**: Full mix-and-match dropdowns for all card/event SFX, dedicated volume slider for `Cho Ki` (50% default), sequential `Ha → Ki → Mi` combo voice while `Motif` is active, full `v0.115.0` melody-reset support for All 3 Melodies Triggered, and verified compatibility with **More Fool Animations**.

### Attribution & Disclaimer
- Built-in tracks and in-game catalog listings/downloads are sourced from **Hajihami Station (`hajihami.com`, contact: `pinkillqaq`, `asaxinw@gmail.com`)** and their respective community creators.
- All audio and music clips are strictly for **personal, non-commercial entertainment**. Please respect every creator's work. Rights holders may contact the author via GitHub Issues or Steam Workshop for immediate removal.
- **Credit**: **Gemini Neon (氖基米)** contributed to the creation of this mod.
