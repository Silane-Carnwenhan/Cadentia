# Cadentia ENGINE_LICENSES（暫定版 Ver0.1 / 2026-12-05）

各モジュールが初回セットアップで**利用者のPCにダウンロードする**エンジン・モデルの一覧です。
Cadentia はこれらを同梱・再配布しません。セットアップの前に各モジュールの画面でライセンスを表示し、同意を求めます。
**ライセンスの条件を決めるのは各配布元です。最新の条件は、必ず各配布元のページで確認してください。**

Engines and models that each module **downloads to your PC** on first setup. Cadentia does not bundle or redistribute them.
Each module shows the licenses and asks for your consent before setup. **The terms are set by each provider; always check the latest terms at the source.**

| モジュール / Module | 取得するもの / Downloaded | 版 / Revision | ライセンス / License（2026-12 時点の確認 / as checked） |
|---|---|---|---|
| Generation（本体に同梱 / in Core） | ACE-Step 1.5（コード / code） | commit `ca1e85fe9430179831e6bc6be790c332190a3866` | MIT |
| | ACE-Step 1.5 のモデル / models | Hugging Face `ACE-Step/*` | 配布元の表示 / see source |
| YuE2 | ComfyUI（推論エンジン / engine） | commit `a277b5bf213e8a44fa34817b7770b54f86ef4cea`（v0.46.0） | GPL-3.0 |
| | YuE2-3B（int8 版 / int8） | Hugging Face `Comfy-Org/YuE2`（元の重み / original: `m-a-p/YuE2-3B`） | CC BY-NC 4.0（個人クリエイター向けの追加許諾あり。YuE の README のライセンス表を参照 / see YuE README for the creator permission） |
| MiniMax3 | ComfyUI | 上と同じ / same as above | GPL-3.0 |
| | MiniMax-Music3（int8 版 / int8） | ComfyUI 公式の手順のファイル / files from the official ComfyUI workflow | MiniMax-Music3 Community License（画面に名称を表示、生成物の公開時は機械生成の明示などの条件あり / naming and AI-disclosure conditions） |
| HeartMuLa | HeartMula-OPTIMIZED-8GB（エンジン / engine） | commit `37db490dfef67d73650f2a9ace103d52ca03d20b` | Apache-2.0 |
| | HeartMuLa-oss-3B-happy-new-year, HeartCodec-oss-20260123, HeartMuLaGen | Hugging Face `HeartMuLa/*` | Apache-2.0 |
| Stem | Music-Source-Separation-Training（推論コード / code） | commit `732b0d94ffa3b57ff9df60071b0a1fea160ef2b4` | MIT |
| | Mel-Band RoFormer（2分割 / 2-stem） | Hugging Face `KimberleyJSN/melbandroformer` | MIT（配布元の表示 / as stated by the provider） |
| | HTDemucs 6 stems（6分割 / 6-stem）・demucs 4.0.1 | `dl.fbaipublicfiles.com/demucs/...5c90dfd2-34c22ccb.th` | MIT |

- ComfyUI（GPL-3.0）は、利用者のPCで別のプログラムとして起動し、ローカルの通信で使います。Cadentia は ComfyUI を同梱・改変しません。
  ComfyUI (GPL-3.0) runs as a separate program on your PC and is used over local HTTP. Cadentia does not bundle or modify it.
- 生成した音声の扱いは、各モデルのライセンスに従ってください。非営利の条件（CC BY-NC）があるモデルでは、利用目的にご注意ください。
  Use of generated audio is subject to each model's license. Note the non-commercial terms (CC BY-NC) where they apply.
