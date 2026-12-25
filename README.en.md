# Unlocking the Terminal

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Unlocking the Terminal](guia/assets/banner-en.jpg)](https://inematds.github.io/desbloqueio-do-terminal/guia/en/)

## What it is

You already use ChatGPT and Claude, but nothing runs on its own: everything waits for you to open the chat. This project is a page for business owners, managers and executives to understand the AI "workshop": the **engines** (AI models), the **tools** (terminal, APIs and MCP) and the **mechanics** (AI agents). It gives the view of the person who runs the shop, not the one fixing the car, and uses the 5-step autonomy ladder (AL1 to AL5) to say which step each task is on. It is free, read-only, and needs only a chat AI to try the prompt on the page.

## 📖 User guide

Full guide (explainer page): **https://inematds.github.io/desbloqueio-do-terminal/guia/en/**

## Prompt to paste into your AI

The full prompt is in the "In practice" section of the guide.

## How much it costs

The guide, the prompt, and the videos are free. To try the prompt, you need access to an AI chatbot, like Claude or ChatGPT. If it's a paid one, the plan you already have works: check the price on the official website. The kit doesn't charge for usage.

- **🧠 AI:** Explains the repair shop, asks about 5 of your tasks, tells you which rung each one is on, and writes a summary. The conversation counts toward your plan's limit.
- **⚙️ Software, no AI:** The page opens in your browser, with nothing to install. Reading, copying the prompt, and watching the videos doesn't use any AI.

## What’s in the kit

This kit helps you find out where each task in your business falls on the autonomy ladder and decide what to hand off to AI. Here’s what you get:

**The main pieces**

- **[A prompt you can paste into your AI](guia/index.html)**: asks you for five real tasks from your business and tells the AI to identify the current rung, the next rung, and what it would take to get there for each task.
- **[The autonomy ladder in 5 rungs](guia/index.html)**: shows what you do and what the AI does on each rung, from doing everything yourself to having the AI run on its own.
- **[A tour of the AI repair shop](guia/index.html)**: explains and compares engines (AI models), tools (what connects AI to your everyday work), and mechanics (AI agents).

**What else is included**

- **[The prompt in English and Spanish](guia/en/index.html)**: gives you the same prompt, ready to copy in two more languages, along with the translated page.
- **[Project videos](guia/videos.json)**: includes an explainer and a short video, both in Portuguese, that you can watch right on the page.

---

## The process, start to finish

1. 🧠 **Source**: a video by Nei (talk after the executives' immersion), received by inemavox and transcribed in `fonte/transcript.txt` (in Portuguese).
2. 🧠 **Direction**: audience of executives, managers and owners; the workshop analogy; ladder AL1 to AL5 (`niveis-autonomia` kit).
3. 🤖 **Page**: `novo-guia.py` builds `guia/index.html` (PT), `guia/en/` and `guia/es/` from `corpo.pt.html`; banners and photos via Codex.
4. ⚙️ **Check**: `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py .` until READY; independent reviewer.
5. ⚙️ **Publishing**: commit and push; Pages deploys through GitHub Actions.
6. 🤖 **Videos** (reel, proposal explainer and short promo) through `/explicavideo` in inemaccbot, on the lives3 and lives1 channels.

## Technical setup

There is nothing to install: it is a static page (`guia/index.html`, no build). Source and script: `fonte/`, `roteiro.md`. State and next steps: `CONTINUAR.md`.
