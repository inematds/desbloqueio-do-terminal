# Desbloqueio do Terminal

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Desbloqueio do Terminal](guia/assets/banner.jpg)](https://inematds.github.io/desbloqueio-do-terminal/guia/)

## O que é

Você já usa ChatGPT e Claude, mas nada roda sozinho: tudo espera você abrir o chat. Este projeto é uma página para donos, gerentes e executivos entenderem a "oficina" da IA: os **motores** (modelos de IA), as **ferramentas** (terminal, APIs e MCP) e os **mecânicos** (agentes de IA). Dá a visão de quem dirige, não de quem conserta, e usa a escada de autonomia de 5 degraus (AL1 a AL5) para dizer em que degrau cada tarefa está. É grátis, é só ler e precisa apenas de uma IA de chat para testar o pedido da página.

## 📖 Guia de uso

Guia completo (página explicativa): **https://inematds.github.io/desbloqueio-do-terminal/guia/**

## Pedido para colar na sua IA

O pedido completo está na seção "Na prática" do guia.

## Quanto custa

O guia, o pedido e os vídeos são gratuitos. Para testar o pedido, você precisa ter acesso a uma IA de chat, como o Claude ou o ChatGPT. Se ela for paga, vale o plano que você já tem: confira o preço no site oficial. O kit não cobra por uso.

- **🧠 IA:** Explica a oficina, pergunta sobre 5 tarefas suas, diz o degrau de cada uma e faz um resumo. A conversa gasta o limite do seu plano.
- **⚙️ Programa, sem IA:** A página abre no navegador, sem instalar nada. Ler, copiar o pedido e ver os vídeos não gasta IA.

## O que vem no kit

Este kit serve para você descobrir em que degrau de autonomia está cada tarefa do seu negócio e decidir o que passar para a IA. Para isso, você recebe:

**As peças principais**

- **[Pedido para colar na sua IA](guia/index.html)**: pede 5 tarefas reais suas e orienta a IA a dizer o degrau de hoje, o próximo e o que falta para chegar lá.
- **[Escada de 5 degraus](guia/index.html)**: mostra o que você faz e o que a IA faz em cada degrau, do trabalho manual à IA que roda sozinha.
- **[Mapa da oficina de IA](guia/index.html)**: explica e compara motores (modelos de IA), ferramentas (o que liga a IA ao trabalho) e mecânicos (agentes).

**O que vem junto**

- **[Pedido em inglês e espanhol](guia/en/index.html)**: traz o mesmo pedido pronto para copiar em mais dois idiomas, junto com a página traduzida.
- **[Vídeos do projeto](guia/videos.json)**: reúne um vídeo explicativo e um vídeo curto, em português, para você assistir na própria página.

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
