# Kiru Mosaic Guide & Multilingual Resource Directory

A quick technical and user reference for [Kiru Mosaic](https://kiru-mosaic.net/), a free browser-based cut-to-reveal photo game and ASMR cutting video maker built to run locally with no sign-up and no server uploads.

## Core Routes (English)

| Route | Purpose | Key Features |
|---|---|---|
| [`/`](https://kiru-mosaic.net/) | Main Cutting Stage | 3D cutting stage, alternating horizontal/vertical slices, up to 126 cuts / 4,096 mosaic pieces (Lv.1–7), auto-cut intro demo, `H` to hide UI |
| [`/daily`](https://kiru-mosaic.net/daily) | UTC Daily Challenge | Fresh daily cut-to-reveal puzzle, local streak tracking, dynamic spoiler-free `"I Know It!"` share cards |
| [`/cutting-video-maker`](https://kiru-mosaic.net/cutting-video-maker) | Local Video & GIF Maker | Custom local image input, `9:16` / `1:1` / `Original` video export with synthesized audio, GIF89a export, Cliffhanger stop-frame, subtle bottom-left `kiru-mosaic.net` safe-zone badge |
| [`/soap-cutting-game`](https://kiru-mosaic.net/soap-cutting-game) | Soap Cutting Mode | Dedicated soap-cutting entry with tactile slicing feedback and Web Audio API sound synthesis |

## Multilingual Editions

Kiru Mosaic ships 32 localized pages across four languages:

| Language | Entry Route | Description |
|---|---|---|
| English | [`/`](https://kiru-mosaic.net/) | Full browser cutting game, daily challenge, and video maker |
| Japanese (日本語) | [`/ja`](https://kiru-mosaic.net/ja) | 切るたび見えるモザイク — 6種類の質感とASMR効果音・動画/GIF作成対応 |
| Traditional Chinese (繁體中文) | [`/zh-Hant`](https://kiru-mosaic.net/zh-Hant) | 切開馬賽克 — 免註冊、免上傳的瀏覽器切割遊戲與短影片匯出工具 |
| Korean (한국어) | [`/ko`](https://kiru-mosaic.net/ko) | 자를수록 드러나는 모자이크 브라우저 게임 및 ASMR 컷팅 영상 메이커 |

## Engine & Export Parameters

| Parameter | Specification |
|---|---|
| Max cuts / subdivision | 126 cuts / 4,096 mosaic pieces (Lv.1–7) |
| Materials (6) | Jelly, Soap, Ice, Sand, Cake, Chocolate |
| Knives / Tools | 6 selectable tools |
| Audio Engine | Local Web Audio API real-time synthesis (zero external audio files required) |
| Game Modes | Standard reveal, Rush 60s timed challenge, Omikuji draw mode, UTC Daily |
| Gallery & State | 16 unlockable original gallery images stored in `localStorage` |
| Video / GIF Export | `9:16`, `1:1`, `Original` with audio; GIF89a looping export |
| Export Badge | Subtle bottom-left `kiru-mosaic.net` safe-zone badge |
| Privacy & Storage | Pure client-side execution; no account, no cloud upload; Playable Surprise Links encoded purely in URL hash |

## Independent Tool Notice

Kiru Mosaic is an independent browser-based interactive toy and video utility. For questions or feedback, contact `support@kiru-mosaic.net` or visit [`https://kiru-mosaic.net/about`](https://kiru-mosaic.net/about).
