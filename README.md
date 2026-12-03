# Cadentia

**Windows で動く、ローカルの AI 音楽生成ハブ**
Local AI music generation hub for Windows

> 🚧 **近日公開 / Coming soon**
> インストーラーは準備が整いしだい、このページの [Releases](../../releases) で公開します。
> Installers will be published in [Releases](../../releases) when ready.

---

## 日本語

### Cadentia とは
Cadentia（カデンティア）は、自分の PC の中だけで音楽を生成・加工できるデスクトップアプリです。
本体（Core）に、機能ごとの「モジュール」をつないで使います。必要なモジュールだけを入れ、いらなくなったら外せます。

名前はラテン語の *cadentia*（cadence ＝ 音楽の流れ・終止）に由来します。

### 主なモジュール
| 分類 | モジュール | 内容 |
|---|---|---|
| 生成 | Generation / YuE2 / MiniMax-Music3 / HeartMuLa | スタイルと歌詞から曲を生成（ACE-Step 1.5 ほか、無料で使えるモデル） |
| 取り込み | Load | 手持ちの曲（WAV・FLAC・MP3・OGG・DRM のない M4A）を読み込む |
| 分離 | Stem | ボーカルと伴奏の2分割、6パートへの分割 |
| 保存・変換 | Save / Convert | 無劣化の WAV で保存、MP3 に変換 |
| 再生・歌詞 | Player / Lyrics | 再生しながら歌詞を表示、歌詞の入力・編集 |

### 特徴
- **ローカルで完結**：生成も加工も自分の PC の中で行います（モデルの初回ダウンロードを除く）。
- **モデルは同梱しません**：各モジュールの初回セットアップで、配布元のライセンスを表示し、同意したうえで利用者自身がダウンロードします。
- **動作の目安**：Windows 11、NVIDIA の GPU（VRAM 8GB 以上を推奨。モジュールにより異なります）。

### 配布の予定
- Cadentia は**無料**で使えるソフトウェアとして配布する予定です。寄付は任意で、寄付の有無で機能は変わりません。
- 有志が独自のモジュールを作れるよう、**MDK（モジュール開発キット）**も無料で公開する予定です。
- ライセンスと第三者の権利表記は、インストーラーの公開と同時に掲載します。

### ご注意
- 生成した曲・加工した曲の扱いは、各モデルのライセンスと、元にした素材の権利に従ってください。
- 権利を持たない曲や、利用が許されていない曲を読み込んだり加工したりしないでください。

---

## English

### What is Cadentia?
Cadentia is a desktop app for generating and editing music entirely on your own PC.
You connect feature "modules" to the Core and install only the ones you need.

The name comes from the Latin *cadentia* (cadence — the flow and resolution of music).

### Main modules
| Category | Module | Description |
|---|---|---|
| Generation | Generation / YuE2 / MiniMax-Music3 / HeartMuLa | Generate songs from a style prompt and lyrics (ACE-Step 1.5 and other freely available models) |
| Import | Load | Import your own audio (WAV, FLAC, MP3, OGG, DRM-free M4A) |
| Separation | Stem | Split into vocals / accompaniment, or into 6 parts |
| Save / Convert | Save / Convert | Save as lossless WAV, convert to MP3 |
| Playback / Lyrics | Player / Lyrics | Show lyrics while playing, enter and edit lyrics |

### Highlights
- **Runs locally**: generation and editing happen on your PC (except the first model download).
- **Models are not bundled**: on first setup, each module shows the model's license; you download it yourself after agreeing.
- **Requirements (guide)**: Windows 11 and an NVIDIA GPU (8 GB VRAM or more recommended; varies by module).

### Distribution plan
- Cadentia will be distributed as **free** software. Donations are optional and do not unlock features.
- An **MDK (Module Development Kit)** will also be released for free so that anyone can build their own modules.
- License terms and third-party notices will be published together with the installers.

### Notes
- Use of generated or edited audio is subject to each model's license and the rights to your source material.
- Do not import or edit audio you do not have the rights or permission to use.
