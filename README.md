# Desbloqueio do Terminal

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Desbloqueio do Terminal](guia/assets/banner.jpg)](https://inematds.github.io/desbloqueio-do-terminal/guia/)

## O que é

Você já usa ChatGPT e Claude, mas nada roda sozinho: tudo espera você abrir o chat. Este projeto é uma página para donos, gerentes e executivos entenderem a "oficina" da IA: os **motores** (modelos de IA), as **ferramentas** (terminal, APIs e MCP) e os **mecânicos** (agentes de IA). Dá a visão de quem dirige, não de quem conserta, e usa a escada de autonomia de 5 degraus (AL1 a AL5) para dizer em que degrau cada tarefa está. É grátis, é só ler e precisa apenas de uma IA de chat para testar o pedido da página.

## 📖 Guia de uso

Guia completo (página explicativa): **https://inematds.github.io/desbloqueio-do-terminal/guia/**

## Pedido para colar na sua IA

O pedido completo está na seção "Na prática" do guia.

---

## O processo, do início ao fim

1. 🧠 **Fonte**: vídeo do Nei (fala após a imersão com executivos), recebido pelo inemavox e transcrito em `fonte/transcript.txt`.
2. 🧠 **Direção**: público executivos, gerentes e donos; analogia da oficina; escada AL1 a AL5 (kit `niveis-autonomia`).
3. 🤖 **Página**: `novo-guia.py` monta `guia/index.html` (PT), `guia/en/` e `guia/es/` a partir de `corpo.pt.html`; banners e fotos pelo Codex.
4. ⚙️ **Conferência**: `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py .` até PRONTO; revisor independente.
5. ⚙️ **Publicação**: commit e push; o Pages publica por GitHub Actions.
6. 🤖 **Vídeos** (reel, explicativo da proposta e divulgação curta) pelo `/explicavideo` no inemaccbot, nos canais lives3 e lives1.

## Instalação técnica

Não há instalação: é uma página estática (`guia/index.html`, sem build). Fonte e roteiro: `fonte/`, `roteiro.md`. Estado e próximos passos: `CONTINUAR.md`.
