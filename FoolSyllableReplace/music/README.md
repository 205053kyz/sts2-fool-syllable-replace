# 哈基米音乐目录 / Hakimi Music Folder (`music/`)

将任意 `.mp3` / `.ogg` / `.wav` 音乐放入本文件夹，即可被 Mod 自动识别，无需重启游戏。  
Drop any `.mp3` / `.ogg` / `.wav` audio files into this folder to have them automatically detected by the mod—no restart required.

---

## 中文说明

### 支持格式
- `.mp3`（推荐，体积小、兼容好）
- `.ogg`
- `.wav`（需为 **16-bit PCM**，Godot 的 `AudioStreamWav` 不支持 32-bit float）

### 内置音乐列表（8 首）
- `蓝莲哈.mp3`
- `move your body（哈基米版本）.mp3`
- `哈基米摇篮曲.mp3`
- `夜曲.mp3`
- `星基穿越.mp3`
- `I Really Want to Stay at Your House（哈基米）.mp3`
- `Y.M.C.A（哈基米）.mp3`
- `把基米拼好给你.mp3`

### 播放方式与规则
- **局内迷你音乐播放器**：对局内右上角顶部栏下方有一个可折叠的暗金音符胶囊，点击可展开 **随机播放 / 停止播放 / 下拉选歌** 控制条（默认自动联播所有曲目并跨战斗持续，按住胶囊可拖动位置）。
- **卡牌自动触发**：打出 **摇篮曲（`LULLABY`）** 或 **失落鲁特琴（`LOST_LUTE`）** 也会自动触发战斗随机背景音乐（单场战斗仅首次触发，不打断手动播放）。
- **只覆盖背景音乐，保留音效**：播放期间仅静音原版背景音乐，保留全部卡牌/角色/界面音效；音量实时跟随游戏主音量与 BGM 音量滑块。
- **自定义扩展目录**：除了本目录外，也可以将个人音乐放在 `%APPDATA%\SlayTheSpire2\fool_syllable_replace\music\`（创意工坊更新时不会被覆盖），两个目录的音乐会自动合并识别。

---

## English Guide

### Supported Formats
- `.mp3` (recommended)
- `.ogg`
- `.wav` (must be **16-bit PCM**; Godot's `AudioStreamWav` does not support 32-bit float WAV)

### Built-in Tracks (8)
- `蓝莲哈.mp3`
- `move your body（哈基米版本）.mp3`
- `哈基米摇篮曲.mp3`
- `夜曲.mp3`
- `星基穿越.mp3`
- `I Really Want to Stay at Your House（哈基米）.mp3`
- `Y.M.C.A（哈基米）.mp3`
- `把基米拼好给你.mp3`

### How Playback Works
- **In-Run Mini Music Player**: Look for the tiny collapsible gold music pill (`♪`) under the top-right bar during a run. Click to expand **Shuffle / Stop / Track Picker** controls (auto-shuffles all tracks continuously across combats by default; drag the pill to reposition).
- **Card-Triggered BGM**: Playing **Lullaby (`LULLABY`)** or **Lost Lute (`LOST_LUTE`)** also triggers shuffled combat BGM (once per combat, without interrupting manually started music).
- **BGM Override Only (Keeps All SFX)**: Only the vanilla BGM is muted during playback—all card, character, and UI SFX remain intact. Volume follows the game's Master & BGM sliders in real time.
- **Persistent User Folder**: You can also place your own tracks in `%APPDATA%\SlayTheSpire2\fool_syllable_replace\music\` so they won't be overwritten when Steam Workshop updates the mod. Tracks from both folders are merged automatically.
