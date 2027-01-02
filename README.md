<a name="ja"></a>
**日本語** | [English](#en)

こんにちは  
tomhdaです。

日本人で、小さな広告代理店で働いています。  
プロダクトは全てCodex, Claude Codeらが作成したものです。  
私はエンジニアではありませんし、大学もでていません。  
願わくばAIが、私のような人々にとって知能の壁を打破する力になることを願っています。

仕事で使う便利ツールや、個人的に興味のあるプロダクトを製作しています。

# AMD Ryzen AI NPU

AMD Ryzen AI NPU（XDNA 2）で動く言語モデルの推論エンジン、判定モデル、超解像モデルを公開しています。<br>
以下の数値はRyzen AI 7 PRO 350を搭載したノートPCでの実測です。

Hugging Face　[判定モデル](https://huggingface.co/collections/Tomoali/decision-models-for-the-amd-ryzen-ai-npu) · [超解像](https://huggingface.co/collections/Tomoali/super-resolution-models-for-the-amd-ryzen-ai-npu-onnx)

## 言語モデル

### [HIJU](https://github.com/tomhda/HIJU)　<sub>[ビルド済みファイル](https://github.com/tomhda/HIJU/releases/latest)</sub>

HIJU（飛鷲）は、AMD Ryzen AI NPU（XDNA 2）向けに独自開発した言語モデル推論エンジンです。

- **言語モデル:** LFM3-1.7B、Qwen3-1.7B、Qwen3.5-4B（GGUF形式のQ4_0を直接読み込み）
- **判定モデル:** H2O-Lightning-4B

LFM3-1.7Bで投機的デコードを使用した場合、512トークンの文書から200トークンの要約を生成するまでの時間は平均 **1.54秒**（生成速度138トークン/秒）でした。[測定条件と結果](https://github.com/tomhda/HIJU/blob/main/docs/ja/README.md#性能)

H2O-Lightning-4Bに1280×800のスクリーンショット11枚を各12問で送ったところ、1枚あたりの応答時間は中央値 **0.85秒** でした。

## 判定モデル

### [pplx-decider-flash-v1.2-ryzen-ai-npu](https://github.com/tomhda/pplx-decider-flash-v1.2-ryzen-ai-npu)　<sub>[変換済みモデル](https://huggingface.co/Tomoali/pplx-decider-flash-v1.2-ryzen-ai-npu)</sub>

[perplexity-ai/pplx-decider-flash-v1.2](https://huggingface.co/perplexity-ai/pplx-decider-flash-v1.2)（4B）のRyzen AI NPU対応版です。テキストや画像に対するYes/No・多肢選択・スコア評価の質問にまとめて答えます。[FastPrefill](https://github.com/tomhda/pplx-decider-flash-v1.2-ryzen-ai-npu#fast-prefill)を有効にして1280×800のスクリーンショット11枚に各12問を送ったところ、1枚あたりの処理時間は中央値 **3.120秒** でした。

### [h2o-lightning-4b-ryzen-ai-npu](https://github.com/tomhda/h2o-lightning-4b-ryzen-ai-npu)　<sub>[変換済みモデル](https://huggingface.co/Tomoali/h2o-lightning-4b-ryzen-ai-npu)</sub>

[h2oai/h2o-lightning-4b](https://huggingface.co/h2oai/h2o-lightning-4b)のNPU対応版です。テキストや画像の分類・採点に加え、ボタンや入力欄の位置を矩形の座標で返せます。[モード5](https://github.com/tomhda/h2o-lightning-4b-ryzen-ai-npu#packed-questions)では、同じ画面についての質問を6問ずつ並列処理します。1280×800のスクリーンショット11枚に各12問を送ったところ、1枚あたりの応答時間は中央値 **4.992秒** でした。同じモデルは[HIJU](https://github.com/tomhda/HIJU)でも動作し、応答時間はより短くなります。

## 超解像

### [ryzen-ai-npu-super-resolution-notes](https://github.com/tomhda/ryzen-ai-npu-super-resolution-notes)

Real-ESRGAN、SwinIR、AdcSRなどをNPUに移植した際の記録です。内蔵GPUとの速度・画質の比較や、処理の一部をCPUに移して高速化した例、AMDに報告した不具合（[#397](https://github.com/amd/RyzenAI-SW/issues/397) · [#398](https://github.com/amd/RyzenAI-SW/issues/398) · [#402](https://github.com/amd/RyzenAI-SW/issues/402)）と回避策をまとめています。

<details>
<summary>変換済みの超解像モデルを個別にダウンロード</summary>

[realesr-animevideov3](https://huggingface.co/Tomoali/realesr-animevideov3-onnx) · [realesr-general-x4v3](https://huggingface.co/Tomoali/realesr-general-x4v3-onnx) · [4xNomosUni_span_multijpg](https://huggingface.co/Tomoali/4xNomosUni_span_multijpg-onnx) · [SwinIR-M x4](https://huggingface.co/Tomoali/SwinIR-M-x4-realSR-onnx)

[AdcSR](https://huggingface.co/Tomoali/AdcSR-onnx)のダウンロードにはライセンスへの同意が必要です。

</details>

## アーカイブ済み

[d1-2b-ryzen-ai-npu](https://github.com/tomhda/d1-2b-ryzen-ai-npu)、[moss-image-ryzen-ai-npu](https://github.com/tomhda/moss-image-ryzen-ai-npu)、[LFM3-1.7B-NPU2-Turbo](https://github.com/tomhda/LFM3-1.7B-NPU2-Turbo)は、[Artlite](https://github.com/artlite-project/artlite)の方がより高速な完全上位互換のため存在意義がなくなり、アーカイブしました。

[d1-3b-ryzen-ai-npu](https://github.com/tomhda/d1-3b-ryzen-ai-npu)は、[FastFlowLM](https://github.com/ROCm/FastFlowLM)の方がより高速な完全上位互換のため存在意義がなくなり、アーカイブしました。

[minimax-h3-image-ryzen-ai-npu](https://github.com/tomhda/minimax-h3-image-ryzen-ai-npu)は、[Amuse](https://github.com/saddam213/AmuseAI/releases/tag/v4.4.0)の方がより高速な完全上位互換のため存在意義がなくなり、アーカイブしました。

# Windowsアプリ

### [togu-scaler](https://github.com/tomhda/togu-scaler)

TOGU SCALERは、画像・動画の超解像、圧縮ノイズの除去、動画のフレーム補間をローカルで行うWindowsアプリです。動画の1コマでモデルごとの仕上がりを比較し、選んだ設定でファイルを一括変換できます。DirectX 12対応GPUで動作し、拡張キットを導入すると超解像にRyzen AI NPUも使えます。

### [SILframe](https://github.com/tomhda/SILframe)

コマ送りと簡易編集に対応したWindows用動画プレーヤーです。表示中のフレームをコピーしたり、PNGで保存したりできます。動画を複数のカットに分け、カットごとにクロップや回転、速度変更を加えて書き出せます。

### [codex-app-recovery](https://github.com/tomhda/codex-app-recovery)

Windows版Codexが起動ロゴで止まる、送信待ちのメッセージを再開できないといった不具合に対処する非公式ツールです。専用のショートカットから起動すると、アプリの外から応答の途切れを検知し、自動復旧を試みます。

# Chrome拡張

### [SILroom](https://github.com/tomhda/SILroom)

Chatworkのカテゴリーを左側のサイドバーに並べ、ルーム一覧を切り替えられるChrome拡張です。複数のカテゴリーに属するルームはそれぞれに表示されます。DMや自分宛のメッセージがあるルームだけに絞り込むこともできます。

### [silva-edit](https://github.com/tomhda/silva-edit)

SILVA EDITは、Chromeのサイドパネルで動画や音声を編集する拡張機能です。トリミングや音声抽出のほか、1本の動画を複数のクリップに分割したり、複数の動画から同じ時点のフレームを一括でPNGに書き出したりできます。

### [SILHack](https://github.com/tomhda/SILHack)

ChatGPT、Claude、Geminiなどで改行と送信のキーをサイトごとに設定できるChrome拡張です。`Enter` で改行、`Ctrl+Enter` で送信に統一したり、Geminiを開いたときのモデルと思考レベルを指定したりできます。

# AIエージェント向けの取り組み

### [agent-friendly-mark](https://github.com/tomhda/agent-friendly-mark) [![agent-friendly](https://raw.githubusercontent.com/tomhda/agent-friendly-mark/main/badges/badge.svg)](https://github.com/tomhda/agent-friendly-mark)

AIエージェントが操作方法を調べ、作業を実行し、結果まで自分で確認できることを示すマークです。アプリやWebサイト、APIの開発者が基準に沿って自己評価し、バッジから操作ガイドにリンクします。TOGU SCALERとSILframeで採用しています。

判定基準、確認方法、`AGENTS.md` と `llms.txt` のひな形、バッジをWTFPLで公開しています。

---

<a name="en"></a>
[日本語](#ja) | **English**

Hi,  
I'm tomhda.

I'm from Japan and work at a small advertising agency.  
Every product here was built by Codex, Claude Code and other AI tools.  
I'm not an engineer, and I don't have a university degree.<br>
I hope AI can help people like me push past the limits of what we can learn and do on our own.

I build handy tools for my work, and products I'm personally curious about.

# AMD Ryzen AI NPU

I build a language model inference engine, decision models and super-resolution models for AMD Ryzen AI NPUs (XDNA 2).<br>
I measured performance on a laptop with a Ryzen AI 7 PRO 350.

Hugging Face collections · [Decision models](https://huggingface.co/collections/Tomoali/decision-models-for-the-amd-ryzen-ai-npu) · [Super-resolution](https://huggingface.co/collections/Tomoali/super-resolution-models-for-the-amd-ryzen-ai-npu-onnx)

## Language models

### [HIJU](https://github.com/tomhda/HIJU)　<sub>[Prebuilt files](https://github.com/tomhda/HIJU/releases/latest)</sub>

HIJU (飛鷲, "soaring eagle") is a language model inference engine I developed for AMD Ryzen AI NPUs (XDNA 2).

- **Language models:** LFM3-1.7B, Qwen3-1.7B, Qwen3.5-4B (loads Q4_0 GGUF files directly)
- **Decision model:** H2O-Lightning-4B

With LFM3-1.7B and speculative decoding, generating a 200-token summary of a 512-token document took **1.54 seconds** on average, including input processing, with a decode speed of 138 tokens/s. [Benchmark details](https://github.com/tomhda/HIJU#performance)

With H2O-Lightning-4B, median response time was **0.85 seconds** per screenshot across 11 screenshots (1280×800, 12 questions each).

## Decision models

### [pplx-decider-flash-v1.2-ryzen-ai-npu](https://github.com/tomhda/pplx-decider-flash-v1.2-ryzen-ai-npu)　<sub>[NPU model files](https://huggingface.co/Tomoali/pplx-decider-flash-v1.2-ryzen-ai-npu)</sub>

A Ryzen AI NPU port of [perplexity-ai/pplx-decider-flash-v1.2](https://huggingface.co/perplexity-ai/pplx-decider-flash-v1.2), a 4B decision model. It answers yes/no, multiple-choice and scoring questions about text and images in one request. With [FastPrefill](https://github.com/tomhda/pplx-decider-flash-v1.2-ryzen-ai-npu#fast-prefill) enabled, median processing time was **3.120 seconds** per screenshot across 11 screenshots (1280×800, 12 questions each).

### [h2o-lightning-4b-ryzen-ai-npu](https://github.com/tomhda/h2o-lightning-4b-ryzen-ai-npu)　<sub>[NPU model files](https://huggingface.co/Tomoali/h2o-lightning-4b-ryzen-ai-npu)</sub>

This NPU port of [h2oai/h2o-lightning-4b](https://huggingface.co/h2oai/h2o-lightning-4b) can classify and score text and images, and return bounding boxes for buttons and input fields. [Mode 5](https://github.com/tomhda/h2o-lightning-4b-ryzen-ai-npu#packed-questions) processes six questions about the same screenshot in parallel. Median response time was **4.992 seconds** per screenshot across 11 screenshots (1280×800, 12 questions each). The same model also runs on [HIJU](https://github.com/tomhda/HIJU), with shorter response times.

## Super-resolution

### [ryzen-ai-npu-super-resolution-notes](https://github.com/tomhda/ryzen-ai-npu-super-resolution-notes)

My notes on porting Real-ESRGAN, SwinIR, AdcSR and other models to the NPU. They compare speed and image quality with the integrated GPU, explain how moving some operations to the CPU sped up inference, and cover workarounds for issues I reported to AMD ([#397](https://github.com/amd/RyzenAI-SW/issues/397) · [#398](https://github.com/amd/RyzenAI-SW/issues/398) · [#402](https://github.com/amd/RyzenAI-SW/issues/402)).

<details>
<summary>Download individual super-resolution models</summary>

[realesr-animevideov3](https://huggingface.co/Tomoali/realesr-animevideov3-onnx) · [realesr-general-x4v3](https://huggingface.co/Tomoali/realesr-general-x4v3-onnx) · [4xNomosUni_span_multijpg](https://huggingface.co/Tomoali/4xNomosUni_span_multijpg-onnx) · [SwinIR-M x4](https://huggingface.co/Tomoali/SwinIR-M-x4-realSR-onnx)

To download [AdcSR](https://huggingface.co/Tomoali/AdcSR-onnx), you need to accept its license.

</details>

## Archived projects

I archived [d1-2b-ryzen-ai-npu](https://github.com/tomhda/d1-2b-ryzen-ai-npu), [moss-image-ryzen-ai-npu](https://github.com/tomhda/moss-image-ryzen-ai-npu), and [LFM3-1.7B-NPU2-Turbo](https://github.com/tomhda/LFM3-1.7B-NPU2-Turbo) because I consider [Artlite](https://github.com/artlite-project/artlite) a faster, strictly better alternative.

I archived [d1-3b-ryzen-ai-npu](https://github.com/tomhda/d1-3b-ryzen-ai-npu) because I consider [FastFlowLM](https://github.com/ROCm/FastFlowLM) a faster, strictly better alternative.

I archived [minimax-h3-image-ryzen-ai-npu](https://github.com/tomhda/minimax-h3-image-ryzen-ai-npu) because I consider [Amuse](https://github.com/saddam213/AmuseAI/releases/tag/v4.4.0) a faster, strictly better alternative.

# Windows apps

### [togu-scaler](https://github.com/tomhda/togu-scaler)

TOGU SCALER is a Windows app for upscaling images and videos, reducing compression artifacts and interpolating video frames locally. You can compare models on a single frame before applying your settings to a batch of files. It runs on DirectX 12 GPUs, with an optional kit for upscaling on the Ryzen AI NPU.

### [SILframe](https://github.com/tomhda/SILframe)

A Windows video player with frame stepping and built-in editing. You can copy the current frame to the clipboard or save it as a PNG. Split a video into clips, then crop, rotate and adjust the speed of each clip before export.

### [codex-app-recovery](https://github.com/tomhda/codex-app-recovery)

An unofficial recovery tool for the Windows Codex app when it hangs on the startup logo or queued messages won’t resume. The included shortcut starts a helper alongside Codex to detect stalled responses and attempt automatic recovery.

# Chrome extensions

### [SILroom](https://github.com/tomhda/SILroom)

A Chrome extension for switching between Chatwork categories in a sidebar. Rooms appear in every category they belong to. You can also filter the list to direct messages or rooms with messages addressed to you.

### [silva-edit](https://github.com/tomhda/silva-edit)

SILVA EDIT is a video and audio editor for Chrome’s side panel. Along with trimming and extracting audio, you can split a video into clips or export PNG frames from the same timestamp across multiple videos.

### [SILHack](https://github.com/tomhda/SILHack)

A Chrome extension for setting send and newline shortcuts on each chat site, including ChatGPT, Claude and Gemini. You can use `Enter` for a new line and `Ctrl+Enter` to send across sites, and choose which model and thinking level Gemini opens with.

# Tools for AI agents

### [agent-friendly-mark](https://github.com/tomhda/agent-friendly-mark) [![agent-friendly](https://raw.githubusercontent.com/tomhda/agent-friendly-mark/main/badges/badge.svg)](https://github.com/tomhda/agent-friendly-mark)

This mark indicates that an AI agent can find instructions, complete a task and verify the result on its own. Developers check their apps, websites or APIs against the criteria and link the badge to a guide for agents. I use it in TOGU SCALER and SILframe.

The criteria, checks, `AGENTS.md` and `llms.txt` templates and badge are available under the WTFPL.
