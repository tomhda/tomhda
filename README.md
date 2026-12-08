<a name="ja"></a>
**日本語** | [English](#en)

こんにちは  
tomhdaです。

日本人で、小さな広告代理店で働いています。  
プロダクトは全てCodex, Claude Codeらが作成したものです。  
私はエンジニアではありませんし、通常の教育もあまりちゃんと受けていません。  
願わくばAIが、私のようなあまり知能に恵まれなかった人々の力になることを願っています。

仕事で使う便利ツールや、個人的に興味のあるプロダクトを製作しています。

---

## AI 系

### [ryzen-ai-npu-super-resolution-notes](https://github.com/tomhda/ryzen-ai-npu-super-resolution-notes)
AMD Ryzen系のNPUでReal-ESRGAN、Swin-IR、AdcSR等の超解像モデルを動かした際の測定・バグ回避・高速化の記録。未知のバグ（[#397](https://github.com/amd/RyzenAI-SW/issues/397) / [#398](https://github.com/amd/RyzenAI-SW/issues/398) / [#402](https://github.com/amd/RyzenAI-SW/issues/402)）を発見し、AMDに報告しています。
変換したモデル（[realesr-animevideov3](https://huggingface.co/Tomoali/realesr-animevideov3-onnx) / [realesr-general-x4v3](https://huggingface.co/Tomoali/realesr-general-x4v3-onnx) / [4xNomosUni_span_multijpg](https://huggingface.co/Tomoali/4xNomosUni_span_multijpg-onnx) / [SwinIR-M x4](https://huggingface.co/Tomoali/SwinIR-M-x4-realSR-onnx) / [AdcSR](https://huggingface.co/Tomoali/AdcSR-onnx)）はHugging Faceで配布しています。DirectML用のfp32とNPU用のbf16があります。AdcSRはライセンスへの同意が必要です。

### [d1-3b-ryzen-ai-npu](https://github.com/tomhda/d1-3b-ryzen-ai-npu)
Liquid AIの判定モデルd1-3Bを、AMD Ryzen AIのNPUで動かすための実行環境と変換スクリプト。言語モデルとビジョンエンコーダの両方がNPUで動きます。
Ryzen AI 7 PRO 350で毎秒3.51判定、1判定あたり約1.1J、CPU使用率はアイドル時とほぼ同じ。ブラウザ画面の状態判定（ログインフォーム・エラー・ダイアログなど10問）用のプリセット付きで、検証セットの正解率は95.8%。
変換済みモデルは[Hugging Face](https://huggingface.co/Tomoali/d1-3B-ryzen-ai-npu)で配布しています。

### [d1-2b-ryzen-ai-npu](https://github.com/tomhda/d1-2b-ryzen-ai-npu)
Liquid AIの判定モデルd1-2Bを、AMD Ryzen AIのNPUで動かすための実行環境。言語モデルの主な投影演算とビジョンエンコーダ全体がNPUで動きます。
Ryzen AI 7 PRO 350で、推論後のPC全体の物理メモリ増加は中央値4.279GB。
変換済みモデルは[Hugging Face](https://huggingface.co/Tomoali/d1-2B-ryzen-ai-npu)で配布しています。

### [moss-image-ryzen-ai-npu](https://github.com/tomhda/moss-image-ryzen-ai-npu)
text-to-imageモデルMOSS-Image-SFTの4ステップ版（[akhaliq/MOSS-Image-SFT-4-steps](https://huggingface.co/akhaliq/MOSS-Image-SFT-4-steps)のLoRAを統合）を、AMD Ryzen AIのNPUで動かすための実行環境と変換スクリプト。画像サイズは512×512と1024×1024に対応。Transformerの行列積とattentionがNPUで動きます。
Ryzen AI 7 PRO 350で、512×512は読み込み約117秒＋1枚あたり約32秒、1024×1024は読み込み約143秒＋1枚あたり約65秒（読み込みは1回の実行ごと）。
変換済みモデルは[Hugging Face](https://huggingface.co/Tomoali/MOSS-Image-SFT-4-steps-ryzen-ai-npu)で配布しています。

### [minimax-h3-image-ryzen-ai-npu](https://github.com/tomhda/minimax-h3-image-ryzen-ai-npu)
text-to-imageモデルMiniMax-H3-Image（6ステップ）を、AMD Ryzen AIのNPUで動かすための実行環境と変換スクリプト。画像サイズは既定が1024×1024で、768×1344や1344×768など、同じ画素数までの縦長・横長にも対応。Transformerの投影とattention、デコーダの投影がNPUで動きます。
Ryzen AI 7 PRO 350で、1024×1024は1枚あたり368秒（連続6回の中央値）。生成プロセスのメモリとNPUの共有メモリは、合わせて最大4.33GB。
変換済みモデルは[Hugging Face](https://huggingface.co/Tomoali/MiniMax-H3-Image-ryzen-ai-npu)で配布しています。

### [super-resolution-ryzen-ai-npu](https://github.com/tomhda/super-resolution-ryzen-ai-npu)
画像を4倍に拡大するコマンドラインツール。超解像モデル3種（4xNomosUni_span_multijpg / realesr-general-x4v3 / realesr-animevideov3）を、AMD Ryzen AIのNPUで動かします。入力サイズは任意で、512×512のタイルに分けて処理します。
Ryzen AI 7 PRO 350で、512×512→2048×2048の処理は1枚あたり0.9〜2.5秒。モデルの読み込みを含めた起動から終了までは2.4〜5.3秒（どちらもモデルによる）。
モデルは上記ノートのHugging Faceの配布物を使います。

### [ComfyUI-tomhda-RyzenAI-NPU](https://github.com/tomhda/ComfyUI-tomhda-RyzenAI-NPU)
上記のmoss-image-ryzen-ai-npu、minimax-h3-image-ryzen-ai-npu、super-resolution-ryzen-ai-npuをComfyUIから使うためのカスタムノード3つと、見本のワークフロー4本。各ノードはそれぞれのリポジトリのスクリプトを別プロセスで呼び、出力をIMAGEとして返します。

### [h2o-lightning-4b-ryzen-ai-npu](https://github.com/tomhda/h2o-lightning-4b-ryzen-ai-npu)
H2O.aiの判定モデルH2O-Lightning-4Bを、AMD Ryzen AIのNPUで動かすための実行環境と変換スクリプト。テキストや画像についてのyes/no・選択・スコア・位置（box）の問いに、公式と同じAPIで答えます。言語モデルのMLPと投影の行列積と、ビジョンエンコーダがNPUで動きます。
Ryzen AI 7 PRO 350で、1280×800の画面1枚に12問の依頼は中央値60.8秒（公式の重みをCPUのPyTorchで動かすと201.6秒）。画面100枚・1,105問の正解数は1,080（CPUのPyTorchは1,081）。
変換済みモデルは[Hugging Face](https://huggingface.co/Tomoali/h2o-lightning-4b-ryzen-ai-npu)で配布しています。

---

## アプリ

### [TOGU SCALER](https://github.com/tomhda/togu-scaler)
画像・動画をローカル動作で高画質化＋フレーム補間まで超簡単にGUIで行えるようにするWindowsアプリ。
[エージェントフレンドリー](https://github.com/tomhda/agent-friendly-mark)。
GPU（DirectML / CUDA / Vulkan）と AMD Ryzen AI の NPU で動作。上記ノートにあるSwinIRとAdcSRがAMD NPUで動かせます。

### [codex-app-recovery](https://github.com/tomhda/codex-app-recovery)
Windows版Codexの画面フリーズ・内蔵ブラウザ消失・チャット送信不可・スケジュール喪失などの不具合からの復旧をサポートする非公式ツール。

### [SILframe](https://github.com/tomhda/SILframe)
Windows用動画再生プレーヤー。Windows標準の再生アプリのUXをなるべく変えないまま、指定秒数移動・コマ送り・フレーム保存（コピー）などの再生機能に対応しています。
また簡単な編集ツールも組み込んであり、他の編集アプリを開かずにトリミング・クロップ・回転・速度変更などが可能です。[エージェントフレンドリー](https://github.com/tomhda/agent-friendly-mark)。

### [agent-friendly-mark](https://github.com/tomhda/agent-friendly-mark) [![agent-friendly](https://raw.githubusercontent.com/tomhda/agent-friendly-mark/main/badges/badge.svg)](https://github.com/tomhda/agent-friendly-mark)
AIエージェントが使いやすいように作ったもの（ソフト・ウェブサイト・ウェブサービス・API）に付けるマーク。基準・確かめ方・AGENTS.mdとllms.txtのひな形・バッジを置いています。  
上記のTOGU SCALERとSILframeはこの基準で作っています。WTFPLライセンス。

---

## Chrome 拡張

### [SILroom](https://github.com/tomhda/SILroom)
Chatworkのトークルーム周りのUIを改善し、カテゴリ分けした部屋をSlackのワークスペースのような見た目に改造するChrome拡張機能。  
完全無料・オープンソース・有料化予定無し。

### [silva-edit](https://github.com/tomhda/silva-edit)
Chromeのサイドパネルから簡単な動画/音声の編集ができる拡張機能。  
トリミング・クロップ・回転・再生速度変更・3回までの繰り返し再生・音量増減・ステレオ化・複数分割動画の分離書き出し・複数動画の特定秒数サムネ一括書き出し・複数音源の一括ステレオ化に対応。  
編集ソフトを開くまでもない編集が多い方、Microsoft Clipchampに辟易としている方にオススメ

### [SILHack](https://github.com/tomhda/SILHack)
ChatGPT / Claude / Gemini / Perplexity / Messenger で「Enter で改行、Ctrl+Enter で送信」にそろえる拡張機能。  
Gemini のモード自動選択、Chatwork のタグ挿入ボタン付与機能もあり。

---

## よく使うもの
Claude Code / Codex / JavaScript（Chrome 拡張）/ Python / Google Apps Script / Firebase

<br>

---
---

<a name="en"></a>
[日本語](#ja) | **English**

Hi,  
I'm tomhda.

I'm from Japan and work at a small advertising agency.  
Every product here was built by Codex, Claude Code and other AI tools.  
I'm not an engineer, and I never really got much of a proper education.  
My hope is that AI can become a real source of strength for people like me, who weren't blessed with much intelligence.

I build handy tools for my work, and products I'm personally curious about.

---

## AI

### [ryzen-ai-npu-super-resolution-notes](https://github.com/tomhda/ryzen-ai-npu-super-resolution-notes)
Notes from running super-resolution models such as Real-ESRGAN, SwinIR and AdcSR on AMD Ryzen AI NPUs: measurements, bug workarounds and speedups. I found previously unknown bugs ([#397](https://github.com/amd/RyzenAI-SW/issues/397) / [#398](https://github.com/amd/RyzenAI-SW/issues/398) / [#402](https://github.com/amd/RyzenAI-SW/issues/402)) and reported them to AMD.
The converted models ([realesr-animevideov3](https://huggingface.co/Tomoali/realesr-animevideov3-onnx) / [realesr-general-x4v3](https://huggingface.co/Tomoali/realesr-general-x4v3-onnx) / [4xNomosUni_span_multijpg](https://huggingface.co/Tomoali/4xNomosUni_span_multijpg-onnx) / [SwinIR-M x4](https://huggingface.co/Tomoali/SwinIR-M-x4-realSR-onnx) / [AdcSR](https://huggingface.co/Tomoali/AdcSR-onnx)) are on Hugging Face, in fp32 for DirectML and bf16 for the NPU. AdcSR requires agreeing to its license.

### [d1-3b-ryzen-ai-npu](https://github.com/tomhda/d1-3b-ryzen-ai-npu)
Runtime and conversion scripts for running Liquid AI's decision model d1-3B on the AMD Ryzen AI NPU. Both the language model and the vision encoder run on the NPU.
On a Ryzen AI 7 PRO 350 it gives 3.51 decisions per second at about 1.1 J each, with CPU usage unchanged from idle. Includes a preset for browser screen-state checks (10 questions such as login forms, errors and dialogs) with 95.8% accuracy on the held-out set.
The converted model is on [Hugging Face](https://huggingface.co/Tomoali/d1-3B-ryzen-ai-npu).

### [d1-2b-ryzen-ai-npu](https://github.com/tomhda/d1-2b-ryzen-ai-npu)
Runtime for running Liquid AI's decision model d1-2B on the AMD Ryzen AI NPU. The language model's main dense projections and the complete vision encoder run on the NPU.
On a Ryzen AI 7 PRO 350, the whole-PC physical RAM increase after inference is a median 4.279 GB.
The converted model is on [Hugging Face](https://huggingface.co/Tomoali/d1-2B-ryzen-ai-npu).

### [moss-image-ryzen-ai-npu](https://github.com/tomhda/moss-image-ryzen-ai-npu)
Runtime and conversion scripts for running the MOSS-Image-SFT 4-step text-to-image model ([akhaliq/MOSS-Image-SFT-4-steps](https://huggingface.co/akhaliq/MOSS-Image-SFT-4-steps) LoRA merged) on the AMD Ryzen AI NPU. Supported image sizes: 512×512 and 1024×1024. The transformer's matrix products and attention run on the NPU.
On a Ryzen AI 7 PRO 350, 512×512 takes 117 s to load plus 32 s per image, and 1024×1024 takes 143 s to load plus 65 s per image (loading is once per run).
The converted model is on [Hugging Face](https://huggingface.co/Tomoali/MOSS-Image-SFT-4-steps-ryzen-ai-npu).

### [minimax-h3-image-ryzen-ai-npu](https://github.com/tomhda/minimax-h3-image-ryzen-ai-npu)
Runtime and conversion scripts for running the six-step text-to-image model MiniMax-H3-Image on the AMD Ryzen AI NPU. It generates 1024×1024 images by default, and portrait or landscape sizes up to the same pixel count, such as 768×1344 and 1344×768. The transformer's projections and attention and the decoder's projections run on the NPU.
On a Ryzen AI 7 PRO 350, one 1024×1024 image takes 368 s end to end (median of six back-to-back runs). The generation processes' memory plus NPU shared memory peaks at 4.33 GB.
The converted model is on [Hugging Face](https://huggingface.co/Tomoali/MiniMax-H3-Image-ryzen-ai-npu).

### [super-resolution-ryzen-ai-npu](https://github.com/tomhda/super-resolution-ryzen-ai-npu)
Command-line 4x image upscaler. It runs three super-resolution models (4xNomosUni_span_multijpg / realesr-general-x4v3 / realesr-animevideov3) on the AMD Ryzen AI NPU. Inputs of any size are processed in 512×512 tiles.
On a Ryzen AI 7 PRO 350, processing one 512×512 image into 2048×2048 takes 0.9 to 2.5 s, and 2.4 to 5.3 s from start to exit including model loading, depending on the model.
It uses the model files on Hugging Face listed in the notes above.

### [ComfyUI-tomhda-RyzenAI-NPU](https://github.com/tomhda/ComfyUI-tomhda-RyzenAI-NPU)
Three ComfyUI custom nodes and four example workflows for using moss-image-ryzen-ai-npu, minimax-h3-image-ryzen-ai-npu and super-resolution-ryzen-ai-npu above from ComfyUI. Each node starts that repository's script as a separate process and returns its output as an IMAGE.

### [h2o-lightning-4b-ryzen-ai-npu](https://github.com/tomhda/h2o-lightning-4b-ryzen-ai-npu)
Runtime and conversion scripts for running H2O.ai's decision model H2O-Lightning-4B on the AMD Ryzen AI NPU. It answers yes/no, choice, score and box questions about text and images through the official API. The language model's MLP and projection matrix multiplications and the vision encoder run on the NPU.
On a Ryzen AI 7 PRO 350, a request with 12 questions about one 1280×800 screenshot takes a median 60.8 s (201.6 s for the official weights in PyTorch on the CPU). Of 1,105 questions on 100 screenshots, 1,080 are answered correctly (1,081 for PyTorch on the CPU).
The converted model is on [Hugging Face](https://huggingface.co/Tomoali/h2o-lightning-4b-ryzen-ai-npu).

---

## Apps

### [TOGU SCALER](https://github.com/tomhda/togu-scaler)
A Windows app that makes local image/video upscaling and frame interpolation super easy through a GUI.
[Agent-friendly](https://github.com/tomhda/agent-friendly-mark).
Runs on GPU (DirectML / CUDA / Vulkan) and the AMD Ryzen AI NPU. SwinIR and AdcSR from the notes above run on the AMD NPU.

### [codex-app-recovery](https://github.com/tomhda/codex-app-recovery)
An unofficial tool that helps you recover from problems in the Windows Codex app: frozen screens, the built-in browser disappearing, chats that won't send, lost schedules, and more.

### [SILframe](https://github.com/tomhda/SILframe)
A video player for Windows. It keeps the UX of the stock Windows player as intact as possible while adding playback features such as jumping by a set number of seconds, frame-by-frame stepping, and saving (or copying) the current frame.
It also has simple editing tools built in, so you can trim, crop, rotate and change speed without opening another editing app. [Agent-friendly](https://github.com/tomhda/agent-friendly-mark).

### [agent-friendly-mark](https://github.com/tomhda/agent-friendly-mark) [![agent-friendly](https://raw.githubusercontent.com/tomhda/agent-friendly-mark/main/badges/badge.svg)](https://github.com/tomhda/agent-friendly-mark)
A mark for anything built so AI agents can use it easily: software, websites, web services, APIs. The repository holds the criteria, how to check them, templates for AGENTS.md and llms.txt, and the badge.  
TOGU SCALER and SILframe above are built to these criteria. Licensed under WTFPL.

---

## Chrome Extensions

### [SILroom](https://github.com/tomhda/SILroom)
A Chrome extension that improves Chatwork's chat room UI and turns your categorized rooms into a Slack-style workspace layout.  
Completely free and open source, with no plans to charge for it.

### [silva-edit](https://github.com/tomhda/silva-edit)
A Chrome extension for quick video/audio edits right from the browser's side panel.  
Supports trimming, cropping, rotation, playback speed, loop playback (up to 3 times), volume up/down, stereo conversion, exporting split segments separately, batch thumbnail export at a set time from multiple videos, and batch stereo conversion of multiple audio files.  
Recommended if you often make edits too small to bother opening an editor for, or if you're fed up with Microsoft Clipchamp.

### [SILHack](https://github.com/tomhda/SILHack)
A Chrome extension that makes ChatGPT / Claude / Gemini / Perplexity / Messenger behave the same way: Enter for a new line, Ctrl+Enter to send.  
Also auto-selects the best available Gemini mode and adds tag-insert buttons to Chatwork.

---

## Tools I use
Claude Code / Codex / JavaScript (Chrome extensions) / Python / Google Apps Script / Firebase
