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

AMD Ryzen AI NPU（XDNA 2）向けに公開AIモデルを移植・最適化し、ローカルで動く推論ツールを開発しています。<br>
開発と性能測定には、Ryzen AI 7 PRO 350を搭載したノートPCを使っています。

Hugging Face　[判定モデル](https://huggingface.co/collections/Tomoali/decision-models-for-the-amd-ryzen-ai-npu) · [画像生成](https://huggingface.co/collections/Tomoali/image-generation-models-for-the-amd-ryzen-ai-npu) · [超解像](https://huggingface.co/collections/Tomoali/super-resolution-models-for-the-amd-ryzen-ai-npu-onnx)

## 言語モデル

### [LFM3-Direct](https://github.com/tomhda/LFM3-Direct)　<sub>[ビルド済みファイル](https://github.com/tomhda/LFM3-Direct/releases/tag/v0.1.0)</sub>

[LiquidAI/LFM3-1.7B](https://huggingface.co/LiquidAI/LFM3-1.7B)をNPUで動かす、Windows向けの推論エンジンです。FastFlowLMやRyzen AI Softwareを使わず、NPUのカーネルから独自に実装しました。Attention以外の主な計算をNPUで実行し、会話の続きでは新しく加わった分だけを処理します。128トークンの入力に続けて128トークンを生成したときの速度は、中央値 **59.9トークン/秒** でした。同じPCでのFastFlowLM 1.0.17は43.0トークン/秒です（[各4回の比較](https://github.com/tomhda/LFM3-Direct#performance)）。

### [LFM3-1.7B-NPU2-Turbo](https://github.com/tomhda/LFM3-1.7B-NPU2-Turbo)　<sub>[Windows版](https://github.com/tomhda/LFM3-1.7B-NPU2-Turbo/releases/tag/v0.2.0)</sub>

[LiquidAI/LFM3-1.7B](https://huggingface.co/LiquidAI/LFM3-1.7B)の入力処理を高速化する、Windows向けのFastFlowLM 1.0.17用パッチです。ローカルAPIを通じて、手元のPCでチャットや文章からの情報抽出ができます。Turboで[テキスト56問](https://github.com/tomhda/LFM3-1.7B-NPU2-Turbo/blob/v0.2.0/README.ja.md#プロファイルの選び方)を2周したときの中央値は、最初の文字が届くまで **212.6ミリ秒**、応答完了まで **345.5ミリ秒** でした。

## 判定モデル

### [pplx-decider-flash-v1.2-ryzen-ai-npu](https://github.com/tomhda/pplx-decider-flash-v1.2-ryzen-ai-npu)　<sub>[変換済みモデル](https://huggingface.co/Tomoali/pplx-decider-flash-v1.2-ryzen-ai-npu)</sub>

[perplexity-ai/pplx-decider-flash-v1.2](https://huggingface.co/perplexity-ai/pplx-decider-flash-v1.2)（4B）のRyzen AI NPU対応版です。テキストや画像に対するYes/No・多肢選択・スコア評価の質問にまとめて答えます。[FastPrefill](https://github.com/tomhda/pplx-decider-flash-v1.2-ryzen-ai-npu#fast-prefill)を有効にして1280×800のスクリーンショット11枚に各12問を送ったところ、1枚あたりの処理時間は中央値 **3.120秒** でした。

### [h2o-lightning-4b-ryzen-ai-npu](https://github.com/tomhda/h2o-lightning-4b-ryzen-ai-npu)　<sub>[変換済みモデル](https://huggingface.co/Tomoali/h2o-lightning-4b-ryzen-ai-npu)</sub>

[h2oai/h2o-lightning-4b](https://huggingface.co/h2oai/h2o-lightning-4b)のNPU対応版です。テキストや画像の分類・採点に加え、ボタンや入力欄の位置を矩形の座標で返せます。[モード5](https://github.com/tomhda/h2o-lightning-4b-ryzen-ai-npu#packed-questions)では、同じ画面についての質問を6問ずつ並列処理します。1280×800のスクリーンショット11枚に各12問を送ったところ、1枚あたりの応答時間は中央値 **4.992秒** でした。

### [d1-3b-ryzen-ai-npu](https://github.com/tomhda/d1-3b-ryzen-ai-npu)　<sub>[変換済みモデル](https://huggingface.co/Tomoali/d1-3B-ryzen-ai-npu)</sub>

[LiquidAI/d1-3B](https://huggingface.co/LiquidAI/d1-3B)の言語モデルと画像エンコーダをともにNPUで動かす推論環境です。ログインフォームの有無やページの種類など、ブラウザ画面の10項目を判定するプリセットを用意しました。調整に使わなかった41画面での正解率は **95.8%** でした。

### [d1-2b-ryzen-ai-npu](https://github.com/tomhda/d1-2b-ryzen-ai-npu)　<sub>[変換済みモデル](https://huggingface.co/Tomoali/d1-2B-ryzen-ai-npu)</sub>

[LiquidAI/d1-2B](https://huggingface.co/LiquidAI/d1-2B)をPyTorchなしで動かす軽量な推論環境です。テキストや画像に対する複数の質問を処理し、選択肢ごとの確率を返します。[FastFlowLM版 v0.3.0](https://github.com/tomhda/d1-2b-ryzen-ai-npu/blob/v0.3.0/docs/ja/fastflow.md#長文判定)で各3問を判定したところ、応答時間の中央値は **676トークンで191.9ミリ秒、1,244トークンで289.6ミリ秒** でした（NPU Turbo、ローカルHTTP経由、各32回）。

[v0.2.0での短文測定](https://github.com/tomhda/d1-2b-ryzen-ai-npu/blob/v0.3.0/docs/ja/fastflow.md#短文用の128行npuカーネル)では、123トークン・3問の中央値が **51.88ミリ秒**、別の連続測定でPC全体の消費電力量が1件あたり **2.06 J** でした。

## 画像生成

### [moss-image-ryzen-ai-npu](https://github.com/tomhda/moss-image-ryzen-ai-npu)　<sub>[変換済みモデル](https://huggingface.co/Tomoali/MOSS-Image-SFT-4-steps-ryzen-ai-npu)</sub>

[MOSS-Image-SFT](https://huggingface.co/OpenMOSS-Team/MOSS-Image-SFT)に[4ステップ版のLoRA](https://huggingface.co/akhaliq/MOSS-Image-SFT-4-steps)を統合したNPU版です。テキストから正方形・縦長・横長の画像を生成でき、img2imgにも試験対応しています。高速モードでテキスト埋め込みを再利用し、1024×1024で起動から保存まで **平均103秒** でした（2回計測）。

### [minimax-h3-image-ryzen-ai-npu](https://github.com/tomhda/minimax-h3-image-ryzen-ai-npu)　<sub>[変換済みモデル](https://huggingface.co/Tomoali/MiniMax-H3-Image-ryzen-ai-npu)</sub>

[MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image)のNPU対応版です。6ステップで2048×2048の正方形、1536×2688の縦長、2688×1536の横長画像を直接生成できます。元画像とプロンプトから別の画像を生成するimg2imgにも試験対応しています。高速モードで[セッションの並列読み込み](https://github.com/tomhda/minimax-h3-image-ryzen-ai-npu#parallel-session-loading)を有効にし、テキスト埋め込みを再利用したところ、PNGの保存まで1024×1024で **約3分20秒**（2回とも）、2048×2048で **約8分35秒**（1回計測）でした。

## 超解像

### [super-resolution-ryzen-ai-npu](https://github.com/tomhda/super-resolution-ryzen-ai-npu)

画像の縦横を4倍に拡大するコマンドラインツールです。写真やアニメ向けの超解像モデル3種から選べ、大きな画像は512×512のタイルに分けて処理します。512×512から2048×2048への拡大は、モデルの読み込みとファイル入出力を除き **0.87〜2.45秒** でした。

### [ryzen-ai-npu-super-resolution-notes](https://github.com/tomhda/ryzen-ai-npu-super-resolution-notes)

Real-ESRGAN、SwinIR、AdcSRなどをNPUに移植した際の記録です。内蔵GPUとの速度・画質の比較や、処理の一部をCPUに移して高速化した例、AMDに報告した不具合（[#397](https://github.com/amd/RyzenAI-SW/issues/397) · [#398](https://github.com/amd/RyzenAI-SW/issues/398) · [#402](https://github.com/amd/RyzenAI-SW/issues/402)）と回避策をまとめています。

<details>
<summary>変換済みの超解像モデルを個別にダウンロード</summary>

[realesr-animevideov3](https://huggingface.co/Tomoali/realesr-animevideov3-onnx) · [realesr-general-x4v3](https://huggingface.co/Tomoali/realesr-general-x4v3-onnx) · [4xNomosUni_span_multijpg](https://huggingface.co/Tomoali/4xNomosUni_span_multijpg-onnx) · [SwinIR-M x4](https://huggingface.co/Tomoali/SwinIR-M-x4-realSR-onnx)

[AdcSR](https://huggingface.co/Tomoali/AdcSR-onnx)のダウンロードにはライセンスへの同意が必要です。

</details>

## ComfyUI

### [ComfyUI-tomhda-RyzenAI-NPU](https://github.com/tomhda/ComfyUI-tomhda-RyzenAI-NPU)

MOSS-Image、MiniMax-H3-Image、4倍超解像をComfyUIから使えるカスタムノード4種です。MOSSでの生成から4倍拡大までをつなぐ例や、H3の2K生成、両モデルのimg2imgなど、8本のワークフローを同梱しています。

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

I port and optimize AI models for the AMD Ryzen AI NPU (XDNA 2) and build tools to run them locally.<br>
I use a laptop with a Ryzen AI 7 PRO 350 for development and all the benchmarks below.

Hugging Face collections · [Decision models](https://huggingface.co/collections/Tomoali/decision-models-for-the-amd-ryzen-ai-npu) · [Image generation](https://huggingface.co/collections/Tomoali/image-generation-models-for-the-amd-ryzen-ai-npu) · [Super-resolution](https://huggingface.co/collections/Tomoali/super-resolution-models-for-the-amd-ryzen-ai-npu-onnx)

## Language models

### [LFM3-Direct](https://github.com/tomhda/LFM3-Direct)　<sub>[Prebuilt files](https://github.com/tomhda/LFM3-Direct/releases/tag/v0.1.0)</sub>

A Windows inference engine for [LiquidAI/LFM3-1.7B](https://huggingface.co/LiquidAI/LFM3-1.7B), built on its own NPU kernels without FastFlowLM or Ryzen AI Software. Most of the computation outside attention runs on the NPU, and follow-up messages only process the new tokens. Median generation speed was **59.9 tokens/s** for 128 tokens after a 128-token prompt, compared with 43.0 tokens/s for FastFlowLM 1.0.17 on the same PC ([four runs each](https://github.com/tomhda/LFM3-Direct#performance)).

### [LFM3-1.7B-NPU2-Turbo](https://github.com/tomhda/LFM3-1.7B-NPU2-Turbo)　<sub>[Windows release](https://github.com/tomhda/LFM3-1.7B-NPU2-Turbo/releases/tag/v0.2.0)</sub>

A Windows patch for FastFlowLM 1.0.17 that speeds up prompt processing in [LiquidAI/LFM3-1.7B](https://huggingface.co/LiquidAI/LFM3-1.7B). You can chat with the model or extract information from text through a local API. Across two passes of [56 text prompts](https://github.com/tomhda/LFM3-1.7B-NPU2-Turbo/blob/v0.2.0/README.md#measurements-on-a-ryzen-ai-7-pro-350), Turbo took a median of **212.6 ms** to return the first visible text and **345.5 ms** to finish a request.

## Decision models

### [pplx-decider-flash-v1.2-ryzen-ai-npu](https://github.com/tomhda/pplx-decider-flash-v1.2-ryzen-ai-npu)　<sub>[NPU model files](https://huggingface.co/Tomoali/pplx-decider-flash-v1.2-ryzen-ai-npu)</sub>

A Ryzen AI NPU port of [perplexity-ai/pplx-decider-flash-v1.2](https://huggingface.co/perplexity-ai/pplx-decider-flash-v1.2), a 4B decision model. It answers yes/no, multiple-choice and scoring questions about text and images in one request. With [FastPrefill](https://github.com/tomhda/pplx-decider-flash-v1.2-ryzen-ai-npu#fast-prefill) enabled, median processing time was **3.120 seconds** per screenshot across 11 screenshots (1280×800, 12 questions each).

### [h2o-lightning-4b-ryzen-ai-npu](https://github.com/tomhda/h2o-lightning-4b-ryzen-ai-npu)　<sub>[NPU model files](https://huggingface.co/Tomoali/h2o-lightning-4b-ryzen-ai-npu)</sub>

This NPU port of [h2oai/h2o-lightning-4b](https://huggingface.co/h2oai/h2o-lightning-4b) can classify and score text and images, and return bounding boxes for buttons and input fields. [Mode 5](https://github.com/tomhda/h2o-lightning-4b-ryzen-ai-npu#packed-questions) processes six questions about the same screenshot in parallel. Median response time was **4.992 seconds** per screenshot across 11 screenshots (1280×800, 12 questions each).

### [d1-3b-ryzen-ai-npu](https://github.com/tomhda/d1-3b-ryzen-ai-npu)　<sub>[NPU model files](https://huggingface.co/Tomoali/d1-3B-ryzen-ai-npu)</sub>

Both the language model and the vision encoder of [LiquidAI/d1-3B](https://huggingface.co/LiquidAI/d1-3B) run on the NPU. A preset runs 10 checks on browser screenshots, including identifying the page type and detecting login forms. It achieved **95.8% accuracy** on 41 screenshots held out from tuning.

### [d1-2b-ryzen-ai-npu](https://github.com/tomhda/d1-2b-ryzen-ai-npu)　<sub>[NPU model files](https://huggingface.co/Tomoali/d1-2B-ryzen-ai-npu)</sub>

A lightweight runtime for [LiquidAI/d1-2B](https://huggingface.co/LiquidAI/d1-2B) that works without PyTorch. It answers multiple questions about text or an image with probabilities for each option. With [FastFlowLM support in v0.3.0](https://github.com/tomhda/d1-2b-ryzen-ai-npu/blob/v0.3.0/docs/fastflow.md#long-text), three questions took a median of **191.9 ms at 676 tokens** and **289.6 ms at 1,244 tokens** over local HTTP (NPU Turbo, 32 requests per input).

[Short-text tests with v0.2.0](https://github.com/tomhda/d1-2b-ryzen-ai-npu/blob/v0.3.0/docs/fastflow.md#optional-128-row-npu-kernel) measured **51.88 ms** for three questions at 123 tokens and **2.06 J** of whole-system energy per request in a separate sustained run.

## Image generation

### [moss-image-ryzen-ai-npu](https://github.com/tomhda/moss-image-ryzen-ai-npu)　<sub>[NPU model files](https://huggingface.co/Tomoali/MOSS-Image-SFT-4-steps-ryzen-ai-npu)</sub>

This port of [MOSS-Image-SFT](https://huggingface.co/OpenMOSS-Team/MOSS-Image-SFT) integrates the [four-step LoRA](https://huggingface.co/akhaliq/MOSS-Image-SFT-4-steps). It generates square, portrait and landscape images from text, with experimental support for starting from an existing image (img2img). Two 1024×1024 runs in fast mode with cached text embeddings averaged **103 seconds** each from startup to PNG output.

### [minimax-h3-image-ryzen-ai-npu](https://github.com/tomhda/minimax-h3-image-ryzen-ai-npu)　<sub>[NPU model files](https://huggingface.co/Tomoali/MiniMax-H3-Image-ryzen-ai-npu)</sub>

This port of [MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image) generates images in six steps at native resolutions including 2048×2048, 1536×2688 and 2688×1536. It also supports experimental img2img. With [parallel session loading](https://github.com/tomhda/minimax-h3-image-ryzen-ai-npu#parallel-session-loading) enabled in fast mode and a cached text embedding, generating and saving a PNG took about **3 minutes 20 seconds** at 1024×1024 (both runs) and **8 minutes 35 seconds** at 2048×2048 (one run).

## Super-resolution

### [super-resolution-ryzen-ai-npu](https://github.com/tomhda/super-resolution-ryzen-ai-npu)

This command-line tool upscales images 4× in each dimension. It offers three models for photos and anime and splits large images into 512×512 tiles. Upscaling from 512×512 to 2048×2048 took **0.87–2.45 seconds** depending on the model, excluding model loading and file I/O.

### [ryzen-ai-npu-super-resolution-notes](https://github.com/tomhda/ryzen-ai-npu-super-resolution-notes)

My notes on porting Real-ESRGAN, SwinIR, AdcSR and other models to the NPU. They compare speed and image quality with the integrated GPU, explain how moving some operations to the CPU sped up inference, and cover workarounds for issues I reported to AMD ([#397](https://github.com/amd/RyzenAI-SW/issues/397) · [#398](https://github.com/amd/RyzenAI-SW/issues/398) · [#402](https://github.com/amd/RyzenAI-SW/issues/402)).

<details>
<summary>Download individual super-resolution models</summary>

[realesr-animevideov3](https://huggingface.co/Tomoali/realesr-animevideov3-onnx) · [realesr-general-x4v3](https://huggingface.co/Tomoali/realesr-general-x4v3-onnx) · [4xNomosUni_span_multijpg](https://huggingface.co/Tomoali/4xNomosUni_span_multijpg-onnx) · [SwinIR-M x4](https://huggingface.co/Tomoali/SwinIR-M-x4-realSR-onnx)

To download [AdcSR](https://huggingface.co/Tomoali/AdcSR-onnx), you need to accept its license.

</details>

## ComfyUI

### [ComfyUI-tomhda-RyzenAI-NPU](https://github.com/tomhda/ComfyUI-tomhda-RyzenAI-NPU)

Four custom nodes for MOSS-Image, MiniMax-H3-Image and 4× upscaling. The eight sample workflows include chaining MOSS generation with 4× upscaling, generating native 2K images with H3 and using img2img with either model.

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
