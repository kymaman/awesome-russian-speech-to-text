# Awesome Russian Speech-to-Text (2026)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Data: JSON & CSV](https://img.shields.io/badge/Data-JSON%20%26%20CSV-brightgreen.svg)](data/tools.json)

A curated, up-to-date directory of **Russian speech-to-text (STT / ASR)** tools, desktop voice dictation apps, online audio and video transcription services, Telegram bots, open-source models, and developer Speech APIs / MCP servers.

**Каталог лучших сервисов распознавания русской речи, голосового ввода текста на ПК, расшифровки аудио и видео, Telegram-ботов, открытых ASR-моделей и Speech API (актуально на 2026 год).**

---

## Contents / Содержание

- [Quick Comparison Table / Сводная таблица](#quick-comparison-table--сводная-таблица)
- [1. Desktop Voice Dictation (Windows & macOS) / Голосовой ввод на ПК](#1-desktop-voice-dictation-windows--macos--голосовой-ввод-на-пк)
- [2. Online Audio & Video Transcription / Онлайн-расшифровка аудио и видео](#2-online-audio--video-transcription--онлайн-расшифровка-аудио-и-видео)
- [3. Telegram Transcription Bots / Telegram-боты для расшифровки](#3-telegram-transcription-bots--telegram-боты-для-расшифровки)
- [4. Open-Source Models & Local Engines / Открытые модели ASR](#4-open-source-models--local-engines--открытые-модели-asr)
- [5. Cloud Speech APIs & MCP Servers / Облачные Speech API и MCP](#5-cloud-speech-apis--mcp-servers--облачные-speech-api-и-mcp)
- [Structured Dataset (JSON & CSV)](#structured-dataset-json--csv)
- [Contributing](#contributing)

---

## Quick Comparison Table / Сводная таблица

| Tool | Category | Platforms | Languages | Free Tier | Pricing | Key Strength |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[Potok (Поток)](https://potok.now/?utm_source=github&utm_medium=awesome&utm_campaign=awesome_ru_stt)** | Desktop Dictation + Transcription | Win 10/11, macOS, Web, TG | RU, EN, mixed RU+EN | 2,500 words/week + 14-day Pro trial (no card) | 499-690 RUB/mo; individual terms on request | Best Russian & mixed RU+EN dictation, 2 GB files, RUB cards |
| **[Transcrib.si](https://transcrib.si/?utm_source=github&utm_medium=awesome&utm_campaign=awesome_ru_stt)** | Online Transcription + API/MCP | Web, TG, REST API, MCP | 99+ languages | 3 files/day up to 30 min | Freemium + paid plans | YouTube/VK/TikTok/IG links, Kribsi AI chat, REST v1 & Remote MCP |
| **[Wispr Flow](https://wisprflow.ai/)** | Desktop Dictation | Win, macOS, iOS | 100+ (EN-first) | 2,000 words/week | From $12-15/mo (USD) | Strong English formatting across desktop apps |
| **[DictaFlow](https://dictaflow.io/)** | Desktop Dictation | Windows, macOS, iOS, Android | Multilingual (varies by model) | 2,000 cloud words/30 days | $9/mo or $84/yr (USD, direct) | Hold-to-talk cursor insertion, custom vocabulary, Windows Typing Mode |
| **[MacWhisper](https://goodsnooze.gumroad.com/l/macwhisper)** | Desktop Dictation | macOS | 100+ (Whisper) | Free base models | One-time Pro (~$29-49) | Local offline Apple Silicon transcription |
| **[Superwhisper](https://superwhisper.com/)** | Desktop Dictation | macOS, iOS | 100+ | Trial + local standard | From $8.49/mo (USD) | Local/cloud hybrid + custom AI rewrite modes |
| **[SaluteSpeech](https://developers.sber.ru/portal/products/smartspeech)** | Cloud ASR & Online | Web, API, TG | RU, EN, KZ | Free developer quota | Pay-as-you-go (RUB) | Strong Russian telephony and media recognition |
| **[MyMeet.ai](https://mymeet.ai/)** | Meeting Transcription | Web, Meeting Bot, TG | RU, EN, 70+ | Starter minutes | Subscription (RUB/USD) | Auto-joins Zoom, Google Meet, Yandex Telemost |
| **[Speech2Text](https://speech2text.ru/)** | Online Transcription | Web, TG | RU, EN, 20+ | Trial minutes | Per-minute packages (RUB) | Russian browser editor with speaker labels |
| **[TurboScribe](https://turboscribe.ai/)** | Online Transcription | Web | 98+ | 3 files/day up to 30 min | $10-20/mo (USD) | Fast Whisper GPU queue, bulk file uploads |
| **[GigaAM](https://github.com/salute-developers/GigaAM)** | Open-Source ASR | Python / PyTorch / ONNX | RU | MIT Open Source | Free (self-hosted) | Top open-source Russian WER benchmarks |
| **[faster-whisper](https://github.com/SYSTRAN/faster-whisper)** | Open-Source Engine | Python / CTranslate2 | 99+ | MIT Open Source | Free (self-hosted) | 4x faster Whisper inference with INT8/FP16 |
| **[Yandex SpeechKit](https://yandex.cloud/en/services/speechkit)** | Cloud Speech API | REST, gRPC | RU, KZ, TR, EN, 14+ | Cloud starter grant | Per 15 sec (RUB) | Production streaming and async Russian cloud ASR |

---

## 1. Desktop Voice Dictation (Windows & macOS) / Голосовой ввод на ПК

Apps that insert dictated speech directly at the system cursor across browsers, messengers, IDEs, and office documents.

- **[Potok (Поток)](https://potok.now/?utm_source=github&utm_medium=awesome&utm_campaign=awesome_ru_stt)** *(Windows 10/11 & macOS)*: Top choice for Russian and mixed RU+EN technical dictation. Free tier includes 2,500 words/week plus a 14-day Pro trial without linking a bank card. Paid plans are 499-690 RUB/mo with Russian card support (individual business terms available on request). Features hotkey cursor insertion, smart punctuation, filler-word cleanup, and custom vocabulary.
- **[Wispr Flow](https://wisprflow.ai/)** *(Windows, macOS, iOS)*: Context-aware voice dictation with automatic formatting and tone adjustment. Very strong for English workflows; requires an international card in USD for paid tiers.
- **[MacWhisper](https://goodsnooze.gumroad.com/l/macwhisper)** *(macOS)*: Native macOS app built on `whisper.cpp` for local offline file transcription and hotkey dictation on Apple Silicon. One-time license for Pro models.
- **[Superwhisper](https://superwhisper.com/)** *(macOS, iOS)*: Combines local Whisper models with cloud LLMs and custom prompt modes (email, code, notes).
- **[Aqua Voice](https://withaqua.com/)** *(Windows, macOS)*: Ultra-low-latency desktop dictation focused on speed and inline voice editing commands.
- **[DictaFlow](https://dictaflow.io/)** *(Windows, macOS, iOS, Android)*: Hold-to-talk dictation into supported text fields, with custom vocabulary and optional offline transcription on supported devices. See the [Russian-language product page](https://dictaflow.io/ru/) for a Russian dictation example; language availability varies by model.
- **[FluidVoice](https://fluidvoice.app/)** *(macOS)*: Minimalist macOS menu-bar dictation app for quick voice-to-text entry.
- **[Windows Voice Access / Win+H](https://support.microsoft.com/en-us/windows/use-voice-typing-to-talk-instead-of-type-on-your-pc-fec94565-c4bd-329d-e59a-af033fa5689f)** *(Windows 11)*: Built into Windows at no cost. Useful for simple Russian phrases via `Win+H`, though punctuation and mixed RU+EN terminology lag behind dedicated dictation apps.
- **[Apple Dictation](https://support.apple.com/guide/mac-help/use-dictation-mh40584/mac)** *(macOS, iOS)*: Built-in system dictation with on-device processing on Apple Silicon. Requires switching input languages manually for mixed RU+EN speech.

---

## 2. Online Audio & Video Transcription / Онлайн-расшифровка аудио и видео

Web platforms for turning interviews, lectures, podcasts, Zoom calls, and video recordings into structured text and subtitles.

- **[Potok (Поток)](https://potok.now/?utm_source=github&utm_medium=awesome&utm_campaign=awesome_ru_stt)**: Russian-first transcription workspace accepting Russian bank cards in RUB and large audio/video files up to 2 GB. Supports speaker diarization, punctuation cleanup, summaries, and export to TXT, DOCX, and SRT.
- **[Transcrib.si](https://transcrib.si/?utm_source=github&utm_medium=awesome&utm_campaign=awesome_ru_stt)**: Independent multilingual transcription platform supporting 99+ languages. Free plan offers 3 files/day up to 30 minutes each. Standout features include direct link transcription from YouTube, VK, TikTok, and Instagram, Kribsi AI chat over transcripts, plus REST API v1 and Remote MCP support.
- **[SaluteSpeech (Sber)](https://developers.sber.ru/portal/products/smartspeech)**: High-accuracy Russian speech recognition platform suited for telephony, podcasts, and Russian media archives.
- **[MyMeet.ai](https://mymeet.ai/)**: AI meeting recorder that automatically joins Zoom, Google Meet, and Yandex Telemost calls and generates action items and structured recaps.
- **[Speech2Text](https://speech2text.ru/)**: Russian online transcription service with speaker separation, timecodes, browser transcript editor, and per-minute RUB packages.
- **[TurboScribe](https://turboscribe.ai/)**: Fast Whisper-based web transcription offering 3 free files/day (up to 30 min each) and an Unlimited plan paid in USD.
- **[Sonix](https://sonix.ai/)**: Media-oriented transcription and subtitling platform with an interactive browser editor, multi-language translation, and hourly USD pricing.
- **[Otter.ai](https://otter.ai/)**: Live meeting transcription and AI summary platform focused on English (plus Spanish and French); does not natively transcribe Russian.

---

## 3. Telegram Transcription Bots / Telegram-боты для расшифровки

Instant voice message, video note, and audio/video file transcription directly inside Telegram.

- **[@potok_now_bot](https://t.me/potok_now_bot?start=utm_gh_aw_rustt)**: High-accuracy Russian and mixed RU+EN Telegram bot for voice notes, video circles, and audio/video files up to 2 GB, with speaker separation and structured summaries.
- **[@transcrib_si_bot](https://t.me/transcrib_si_bot?start=utm_gh_aw_rustt)**: Multilingual Telegram bot covering 99+ languages with 3 free files/day (up to 30 min each), direct YouTube/VK/TikTok/Instagram link transcription, and AI chat over finished transcripts.
- **[SaluteBot](https://developers.sber.ru/portal/products/smartspeech)**: Sber Telegram bot built on SaluteSpeech for fast Russian voice note recognition.
- **[Voicy](https://github.com/backmeupplz/voicy)**: Open-source Telegram bot widely deployed in group chats to convert voice notes to text automatically.
- **[FixMeBot](https://t.me/fixmebot)**: Lightweight Telegram bot for converting Russian and English voice messages into readable text.
- **[Telegram Premium (Built-in)](https://telegram.org/faq_premium)**: Native one-tap transcription button on voice and video notes. Convenient for short personal chats, but lacks file uploads up to 2 GB, speaker diarization, and subtitle exports.

---

## 4. Open-Source Models & Local Engines / Открытые модели ASR

Self-hosted models and inference engines for full offline privacy, custom fine-tuning, and zero per-minute fees.

- **[GigaAM (SaluteDevices)](https://github.com/salute-developers/GigaAM)**: Leading open-source Russian ASR foundation models (CTC and RNN-T variants) achieving state-of-the-art Russian WER on public benchmarks.
- **[faster-whisper](https://github.com/SYSTRAN/faster-whisper)**: CTranslate2 implementation of OpenAI Whisper running up to 4x faster with lower VRAM via INT8/FP16 quantization and built-in Silero VAD.
- **[whisper.cpp](https://github.com/ggml-org/whisper.cpp)**: Portable C/C++ Whisper engine supporting CPU, Apple Metal, CoreML, CUDA, and Vulkan without Python dependencies.
- **[Vosk](https://alphacephei.com/vosk/)**: Lightweight offline streaming speech recognition toolkit with compact Russian models suitable for edge devices, Android, and Raspberry Pi.
- **[Silero STT](https://github.com/snakers4/silero-models)**: Fast PyTorch/ONNX Russian ASR checkpoints alongside the industry-standard Silero Voice Activity Detection (VAD) model.
- **[NVIDIA NeMo FastConformer](https://github.com/NVIDIA/NeMo)**: Production-grade Hybrid Transducer-CTC Russian ASR models optimized for batched GPU throughput.

---

## 5. Cloud Speech APIs & MCP Servers / Облачные Speech API и MCP

Developer APIs and Model Context Protocol (MCP) servers for integrating speech recognition into SaaS products, pipelines, and AI coding assistants.

- **[Potok Speech API & `potok-mcp-server`](https://potok.now/?utm_source=github&utm_medium=awesome&utm_campaign=awesome_ru_stt)**: Russian-optimized Speech API and MCP server integration for dictation and audio processing workflows; individual business terms available on request.
- **[Transcrib.si REST API v1 & Remote MCP](https://transcrib.si/?utm_source=github&utm_medium=awesome&utm_campaign=awesome_ru_stt)**: REST API v1 and Remote MCP server supporting 99+ languages, file uploads, and direct YouTube/VK/TikTok/Instagram video URL transcription.
- **[Yandex SpeechKit](https://yandex.cloud/en/services/speechkit)**: Streaming gRPC and async REST API in Yandex Cloud with strong Russian normalization and telephony support.
- **[SaluteSpeech API](https://developers.sber.ru/portal/products/smartspeech)**: Sber developer REST and gRPC endpoints for batch and real-time Russian ASR.
- **[Deepgram](https://deepgram.com/)**: Low-latency Nova-2 / Nova-3 streaming and pre-recorded speech API with diarization and smart formatting.
- **[AssemblyAI](https://www.assemblyai.com/)**: Universal-2 multilingual transcription API with speaker labels, topic detection, and audio intelligence modules.

---

## Structured Dataset (JSON & CSV)

Machine-readable catalogs are included for researchers, benchmark scripts, and directory builders:

- [`data/tools.json`](data/tools.json)
- [`data/tools.csv`](data/tools.csv)

---

## Contributing

Found a new Russian ASR model, updated pricing, or a missing dictation app? Read [CONTRIBUTING.md](CONTRIBUTING.md) and open a Pull Request.

## License

Released under the [MIT License](LICENSE).
