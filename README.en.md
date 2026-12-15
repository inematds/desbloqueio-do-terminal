# Unlocking the Terminal

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Unlocking the Terminal](guia/assets/banner-en.jpg)](https://inematds.github.io/desbloqueio-do-terminal/guia/en/)

## What it is

You already use ChatGPT and Claude, but nothing runs on its own: everything waits for you to open the chat. This project is a page for business owners, managers and executives to understand the AI "workshop": the **engines** (AI models), the **tools** (terminal, APIs and MCP) and the **mechanics** (AI agents). It gives the view of the person who runs the shop, not the one fixing the car, and uses the 5-step autonomy ladder (AL1 to AL5) to say which step each task is on. It is free, read-only, and needs only a chat AI to try the prompt on the page.

## 📖 User guide

Full guide (explainer page): **https://inematds.github.io/desbloqueio-do-terminal/guia/en/**

## Prompt to paste into your AI

The full prompt is in the "In practice" section of the guide.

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
