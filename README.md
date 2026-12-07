# 擁有模型，而不是租模型：Igor Babuschkin 談微調的回歸、開放權重與便宜的資安防禦

YC Lightcone 對談（Igor Babuschkin、Garry Tan、Jared Friedman、Harj Taggar）的非官方深度導讀，繁體中文。

**本導讀由 AI 模型完成，不是人類分析，未經人工逐句校稿。** 字幕為機器產生再經 AI 聽音校對，仍可能有誤。

## 檔案
| 檔案 | 內容 |
|---|---|
| `index.html` | 深度導讀 |
| `igor-babuschkin-river.md` | 導讀 Markdown（由 `research/draft.md.in` 經 `research/resolve_ts.py` 產生） |
| `translation-zh.html` | 全文繁中譯文 |
| `player.html` | 中英雙語字幕播放器 |
| `share_post.md` | 分享文 |
| `images/` | 生圖（16:9／9:16）、SVG 示意圖（桌面／手機版）、og-hero.jpg |
| `research/`、`qa/`、`workflow-log.md` | 研究與查證紀錄、QA 截圖、實際用的模型與次數 |

## 來源
- 影片：<https://www.youtube.com/watch?v=78uR65ljtUU>（2026-12-02 上傳，48:37），版權屬原節目。
- 其他來源見導讀文末〈來源清單〉。

## AI 分工
| 工作 | 模型 |
|---|---|
| 統籌、撰稿、修稿、SVG、QA | Claude Sonnet 5.5 |
| 查證、字幕修詞、事實審、編輯審、驗收 | Claude Sonnet（subagent） |
| 聽音校對、字幕翻譯 | Gemini 4 Hydrogen（agy） |
| 跨模型審稿（只當線索）、生圖、翻譯備援 | Codex |

本案未使用 Opus（含內建 advisor），未跑 Whisper。重要數字以官方或第一手來源為準；AI 審稿意見經主控對照逐字稿或開頁後才採用。

## 版本狀態
2026-12-08 發布：<https://lushinshang.github.io/igor-babuschkin-river/>。
