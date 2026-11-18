---
title: Teacher Parent Bridge
emoji: 🌉
colorFrom: indigo
colorTo: yellow
sdk: static
pinned: false
short_description: AI 國小教師智能共情教練 (Qwen / DeepSeek / Llama)
---

# 🌉 親師心橋樑 (Teacher-Parent Bridge)

**AI 國小教師智能共情教練** — 透過 Hugging Face Router API 呼叫大型語言模型（與第一支 App 的 `google/gemma-4-31B-it` 不同，本專案支援切換 `Qwen/Qwen3.8-27B`、`deepseek-ai/DeepSeek-V4.1-Flash`、`meta-llama/Llama-3.1-8B-Instruct` 等模型），智慧解析家長訊息並生成多維度量化指標與 4 種高情商回覆草稿。

## ✨ 功能特色
- 🤖 **多模型支援**：透過 `https://router.huggingface.co/v1/chat/completions` 呼叫 `Qwen/Qwen3.8-27B` 等模型。
- 📊 **多維度量化儀表板**：自動評估同理心指數、家長焦慮急迫度、情緒基調與核心關注點。
- 💬 **4 款情境化回覆草稿**：溫暖共情版、專業客觀版、行動導向/約訪版、短版安心回覆，支援一鍵複製。
- 💻 **支援雲端與本機執行**：純前端標準 Web App 架構，可直接於 Hugging Face Space 執行，亦可於本機直接雙擊 `index.html` 或透過 Live Server 執行。
