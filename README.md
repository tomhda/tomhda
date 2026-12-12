<a name="ja"></a>
**日本語** | [English](#en)

こんにちは  
tomhdaです。

日本人で、小さな広告代理店で働いています。  
プロダクトは全てCodex, Claude Codeらが作成したものです。  
私はエンジニアではありませんし、通常の教育もあまりちゃんと受けていません。  
願わくばAIが、私のようなあまり知能に恵まれなかった人々の力になることを願っています。

仕事で使う便利ツールや、個人的に興味のあるプロダクトを製作しています。

## AMD Ryzen AI NPU

手元のノートPCで画面の判定や画像の生成・拡大を試しています。以下はRyzen AI 7 PRO 350での実測です。

Hugging Face　[判定モデル](https://huggingface.co/collections/Tomoali/decision-models-for-the-amd-ryzen-ai-npu) · [画像生成](https://huggingface.co/collections/Tomoali/image-generation-models-for-the-amd-ryzen-ai-npu) · [超解像](https://huggingface.co/collections/Tomoali/super-resolution-models-for-the-amd-ryzen-ai-npu-onnx)

### 判定モデル

**[pplx-decider-flash-v1.2](https://github.com/tomhda/pplx-decider-flash-v1.2-ryzen-ai-npu)** · [モデル本体](https://huggingface.co/Tomoali/pplx-decider-flash-v1.2-ryzen-ai-npu)  
テキストや画像について複数の質問にまとめて答えるPerplexityのモデルです。1280×800の画面1枚に12問で、前処理と推論の合計は中央値 **3.25秒** でした。

**[H2O-Lightning-4B](https://github.com/tomhda/h2o-lightning-4b-ryzen-ai-npu)** · [モデル本体](https://huggingface.co/Tomoali/h2o-lightning-4b-ryzen-ai-npu)  
「ボタンはどこにあるか」と聞くと、画面上の位置を矩形で返せます。1280×800の画面1枚に12問で、送信から応答までの中央値は **7.9秒** でした。

**[d1-3B](https://github.com/tomhda/d1-3b-ryzen-ai-npu)** · [モデル本体](https://huggingface.co/Tomoali/d1-3B-ryzen-ai-npu)  
「ログインフォームがあるか」「エラーが出ているか」など、ブラウザ画面を調べる10問のプリセット付き。調整に使わなかった41画面での正解率は **95.8%** でした。

**[d1-2B](https://github.com/tomhda/d1-2b-ryzen-ai-npu)** · [モデル本体](https://huggingface.co/Tomoali/d1-2B-ryzen-ai-npu)  
PyTorchなしで動くLiquid AIの小型判定モデルです。起動前から推論後までのPC全体のメモリ使用量の増加は、中央値で4.28 GBでした。

### 画像生成

**[MOSS-Image-SFT](https://github.com/tomhda/moss-image-ryzen-ai-npu)** · [モデル本体](https://huggingface.co/Tomoali/MOSS-Image-SFT-4-steps-ryzen-ai-npu)  
[4ステップ版のLoRA](https://huggingface.co/akhaliq/MOSS-Image-SFT-4-steps)を統合。読み込み後の生成時間は1枚あたり512×512で約32秒、1024×1024で約65秒です。

**[MiniMax-H3-Image](https://github.com/tomhda/minimax-h3-image-ryzen-ai-npu)** · [モデル本体](https://huggingface.co/Tomoali/MiniMax-H3-Image-ryzen-ai-npu)  
正方形に加え、768×1344の縦長や1344×768の横長にも対応。1024×1024では、読み込みを含めて1枚あたり中央値368秒です。

### 超解像

**[画像を4倍に拡大するコマンドラインツール](https://github.com/tomhda/super-resolution-ryzen-ai-npu)**  
大きな画像は512×512のタイルに分けて処理します。512×512から2048×2048への拡大は、モデル読み込み後で1枚0.87〜2.45秒です。

**[超解像の検証ノート](https://github.com/tomhda/ryzen-ai-npu-super-resolution-notes)**  
Real-ESRGAN、SwinIR、AdcSRなどをNPUで動かした記録です。内蔵GPUとの速度比較、不具合の回避方法、AMDへの報告（[#397](https://github.com/amd/RyzenAI-SW/issues/397) · [#398](https://github.com/amd/RyzenAI-SW/issues/398) · [#402](https://github.com/amd/RyzenAI-SW/issues/402)）をまとめています。

<details>
<summary>変換済みの超解像モデルを個別にダウンロード</summary>

[realesr-animevideov3](https://huggingface.co/Tomoali/realesr-animevideov3-onnx) · [realesr-general-x4v3](https://huggingface.co/Tomoali/realesr-general-x4v3-onnx) · [4xNomosUni_span_multijpg](https://huggingface.co/Tomoali/4xNomosUni_span_multijpg-onnx) · [SwinIR-M x4](https://huggingface.co/Tomoali/SwinIR-M-x4-realSR-onnx)

[AdcSR](https://huggingface.co/Tomoali/AdcSR-onnx)のダウンロードにはライセンスへの同意が必要です。

</details>

### ComfyUI

**[画像生成と4倍拡大のカスタムノード](https://github.com/tomhda/ComfyUI-tomhda-RyzenAI-NPU)**  
MOSS-Image、MiniMax-H3-Image、4倍拡大の3ノード。MOSS-Imageで生成した画像をそのまま4倍に拡大する例など、ワークフローを4本同梱しています。

## Windowsアプリ

- **[TOGU SCALER](https://github.com/tomhda/togu-scaler)**　画像や動画の高画質化と動画のフレーム補間をPC内で行えます。GPUとAMD Ryzen AIのNPUに対応。
- **[SILframe](https://github.com/tomhda/SILframe)**　コマ送りやフレームのコピーができる動画プレーヤー。再生中の動画をそのままトリミングしたり、切り抜いたりできます。
- **[codex-app-recovery](https://github.com/tomhda/codex-app-recovery)**　Windows版Codexが起動ロゴで止まる、メッセージを送れないといったときの非公式復旧ツール。

## Chrome拡張

- **[SILroom](https://github.com/tomhda/SILroom)**　Chatworkのルームをスペースごとに整理。DMを分けたり、通知のあるルームを優先して表示したりできます。
- **[SILVA EDIT](https://github.com/tomhda/silva-edit)**　Chromeのサイドパネルで動画や音声を編集。短く切る、音声だけ取り出す、1コマを画像にする、といった作業に。
- **[SILHack](https://github.com/tomhda/SILHack)**　チャットの改行と送信をサイトごとに設定。「Enterで改行、Ctrl+Enterで送信」にそろえられます。

## AIエージェント向けの取り組み

**[Agent-Friendly Mark](https://github.com/tomhda/agent-friendly-mark)** [![agent-friendly](https://raw.githubusercontent.com/tomhda/agent-friendly-mark/main/badges/badge.svg)](https://github.com/tomhda/agent-friendly-mark)

AIエージェントが使いやすいように作ったアプリやWebサイト、APIに付けるマークです。TOGU SCALERとSILframeでは、このマークからエージェント向けの説明書を開けます。

判定基準、確認方法、`AGENTS.md` と `llms.txt` のひな形、バッジをWTFPLで公開しています。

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

## AMD Ryzen AI NPU

I use the NPU in my PC to check screenshots, generate images and upscale them. I measured the results below on a Ryzen AI 7 PRO 350.

Hugging Face collections · [Decision models](https://huggingface.co/collections/Tomoali/decision-models-for-the-amd-ryzen-ai-npu) · [Image generation](https://huggingface.co/collections/Tomoali/image-generation-models-for-the-amd-ryzen-ai-npu) · [Super-resolution](https://huggingface.co/collections/Tomoali/super-resolution-models-for-the-amd-ryzen-ai-npu-onnx)

### Decision models

**[pplx-decider-flash-v1.2](https://github.com/tomhda/pplx-decider-flash-v1.2-ryzen-ai-npu)** · [Model files](https://huggingface.co/Tomoali/pplx-decider-flash-v1.2-ryzen-ai-npu)  
Perplexity’s model answers several questions about a text or image in one request. For 12 questions sent together about one 1280×800 screenshot, preprocessing and inference took a median of **3.25 seconds**.

**[H2O-Lightning-4B](https://github.com/tomhda/h2o-lightning-4b-ryzen-ai-npu)** · [Model files](https://huggingface.co/Tomoali/h2o-lightning-4b-ryzen-ai-npu)  
Ask “Where is the button?” and the model can return a bounding box. For 12 questions about one 1280×800 screenshot, the median time from sending the request to receiving the response was **7.9 seconds**.

**[d1-3B](https://github.com/tomhda/d1-3b-ryzen-ai-npu)** · [Model files](https://huggingface.co/Tomoali/d1-3B-ryzen-ai-npu)  
A preset checks 10 things on a browser screenshot, including whether a login form or an error message is visible. It reached **95.8% accuracy** on 41 screenshots held out from tuning.

**[d1-2B](https://github.com/tomhda/d1-2b-ryzen-ai-npu)** · [Model files](https://huggingface.co/Tomoali/d1-2B-ryzen-ai-npu)  
Liquid AI’s smaller decision model runs without PyTorch. After inference, the median increase in physical RAM use across the whole PC was 4.28 GB over the pre-launch baseline.

### Image generation

**[MOSS-Image-SFT](https://github.com/tomhda/moss-image-ryzen-ai-npu)** · [Model files](https://huggingface.co/Tomoali/MOSS-Image-SFT-4-steps-ryzen-ai-npu)  
Includes the [four-step LoRA](https://huggingface.co/akhaliq/MOSS-Image-SFT-4-steps). Once the model loads, each image takes about 32 seconds at 512×512 or 65 seconds at 1024×1024.

**[MiniMax-H3-Image](https://github.com/tomhda/minimax-h3-image-ryzen-ai-npu)** · [Model files](https://huggingface.co/Tomoali/MiniMax-H3-Image-ryzen-ai-npu)  
Generates square, portrait and landscape images, including 768×1344 and 1344×768. At 1024×1024 the median was 368 seconds per image, including loading.

### Super-resolution

**[4× command-line upscaler](https://github.com/tomhda/super-resolution-ryzen-ai-npu)**  
The tool splits large images into 512×512 tiles. Upscaling a 512×512 image to 2048×2048 took 0.87–2.45 seconds after model loading, depending on the model.

**[Super-resolution notes](https://github.com/tomhda/ryzen-ai-npu-super-resolution-notes)**  
My experiments with Real-ESRGAN, SwinIR, AdcSR and other models on the NPU. The notes cover speed comparisons with the integrated GPU, workarounds and the bugs I reported to AMD ([#397](https://github.com/amd/RyzenAI-SW/issues/397) · [#398](https://github.com/amd/RyzenAI-SW/issues/398) · [#402](https://github.com/amd/RyzenAI-SW/issues/402)).

<details>
<summary>Download individual super-resolution models</summary>

[realesr-animevideov3](https://huggingface.co/Tomoali/realesr-animevideov3-onnx) · [realesr-general-x4v3](https://huggingface.co/Tomoali/realesr-general-x4v3-onnx) · [4xNomosUni_span_multijpg](https://huggingface.co/Tomoali/4xNomosUni_span_multijpg-onnx) · [SwinIR-M x4](https://huggingface.co/Tomoali/SwinIR-M-x4-realSR-onnx)

To download [AdcSR](https://huggingface.co/Tomoali/AdcSR-onnx), you need to accept its license.

</details>

### ComfyUI

**[Custom nodes for image generation and 4× upscaling](https://github.com/tomhda/ComfyUI-tomhda-RyzenAI-NPU)**  
Three nodes for MOSS-Image, MiniMax-H3-Image and 4× upscaling. The four example workflows include one that generates an image with MOSS-Image and upscales it in a single run.

## Windows apps

- **[TOGU SCALER](https://github.com/tomhda/togu-scaler)** upscales images and videos and interpolates video frames locally. Supports GPUs and the AMD Ryzen AI NPU.
- **[SILframe](https://github.com/tomhda/SILframe)** is a video player with frame stepping and frame copying. You can trim or crop a video right in the player.
- **[codex-app-recovery](https://github.com/tomhda/codex-app-recovery)** is an unofficial recovery tool for the Codex app on Windows. It helps when the app gets stuck on the startup logo or messages won’t send.

## Chrome extensions

- **[SILroom](https://github.com/tomhda/SILroom)** organizes Chatwork rooms into spaces, separates direct messages and prioritizes rooms with notifications.
- **[SILVA EDIT](https://github.com/tomhda/silva-edit)** lets you trim video and audio, extract audio tracks and save individual frames from Chrome’s side panel.
- **[SILHack](https://github.com/tomhda/SILHack)** lets you set keyboard shortcuts for each chat site. You can use Enter for a new line and Ctrl+Enter to send across supported sites.

## Tools for AI agents

**[Agent-Friendly Mark](https://github.com/tomhda/agent-friendly-mark)** [![agent-friendly](https://raw.githubusercontent.com/tomhda/agent-friendly-mark/main/badges/badge.svg)](https://github.com/tomhda/agent-friendly-mark)

A mark for apps, websites and APIs built to be easy for AI agents to use. In TOGU SCALER and SILframe, the badge links directly to the instructions for agents.

The criteria, checks, `AGENTS.md` and `llms.txt` templates and badge are available under the WTFPL.
