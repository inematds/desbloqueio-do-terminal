# CONTINUAR: Desbloqueio do Terminal (atualizado 15/12/2026 ~12:55)

## Pedido do Nei (Telegram, jobs #210361 a #210380)
Projeto de conteúdo: por que dominar terminal, agentes, APIs e MCP faz diferença para executivos, gerentes e donos de empresa. Analogia dele: dono de oficina com vários mecânicos; o dono precisa entender motores, ferramentas e mecânicos, e a especialidade fica com os mecânicos (= agentes de IA). Ligado à escada AL1 a AL5 (`~/projetos/niveis-autonomia`).

Ordem do Nei: "a gente vai fazer apenas **uma página explicativa**" e depois, nesta ordem:
1. a página (guia, padrão INEMA v2, PT/EN/ES);
2. um vídeo **reel** com o mesmo conteúdo (usar o vídeo dele como fonte: `fonte/transcript.txt`);
3. um **vídeo explicativo da proposta**;
4. um **vídeo curto e direto divulgando a página**;
5. "coloque tudo isso no **lives3 e no lives1**".

## Feito
- Fonte: vídeo do Nei (inemavox job d783cbcf), transcrição em `fonte/`.
- Corpo do guia: `~/projetos/output/desbloqueio-do-terminal-guia/corpo.pt.html` (fonte), montado em `guia/index.html`, `guia/en/`, `guia/es/` (`novo-guia.py desbloqueio-do-terminal --monta|--idiomas`).
- Imagens PT: `banner.jpg`, `banner-grade.jpg`, `hero.jpg`, `quem-dono.jpg` (as outras duas `quem-*` e os banners en/es estavam gerando pelo Codex: scripts `quem.sh` e `banners-idiomas.sh` na pasta do output do guia).

## Atualização 13:20
- Imagens conferidas. Guia PT/EN/ES e READMEs prontos e commitados (local, sem remoto). 1ª revisão independente: aprovado 7,5, defeitos corrigidos. `videos.md` tem os 3 pedidos `/explicavideo`.
- Resta: OK do Nei para criar o repo PÚBLICO e publicar; conferência do revisor EN/ES; depois vídeos.

## Publicado (15/12/2026 ~18:25, com OK do Nei para repo público)
- Repo público: https://github.com/inematds/desbloqueio-do-terminal (branch `main`, autor inematds).
- Pages por GitHub Actions (`.github/workflows/pages.yml`, serve a raiz da main; runs verdes): https://inematds.github.io/desbloqueio-do-terminal/guia/ · `/guia/en/` · `/guia/es/` = HTTP 200.
- `pronto-para-revisar.py` = PRONTO. Rolagem horizontal em 360 e 390 px (Playwright, PT/EN/ES, publicado): nenhuma.
- Conferência EN e ES (revisor novo, uma cada): reprovadas 7 porque `banner-en/es` e `banner-grade-en/es` tinham o título em português; banners refeitos pelo Codex com "UNLOCKING THE TERMINAL" / "DESBLOQUEO DE LA TERMINAL" (antigos guardados em `~/projetos/output/desbloqueio-do-terminal-guia/banners-titulo-pt-20261215/`), analogia da oficina no EN deixada fiel ao PT, alt do banner-grade corrigido. Conferência 2: EN aprovado 9, ES aprovado 9 (commit 0f27d21). Registrado no `revisor-nota.py`.
- Sugestões dos revisores não aplicadas (não travam): unificar "peldaños/escalones/nivel" e "alerta/alarma/aviso" no ES; "en el lenguaje de quien maneja" → "dirige"; "Medido" no menu ES; explicar a sigla AL e "README" para leigo; avisar que o kit `niveis-autonomia` está em português; no terminal animado do EN, `vendas-semana.xlsx` e `$ ia`.

## Falta
1. Card no portal (`atualiza-portal`): outra etapa vai fazer. Título sugerido: "desbloqueio-do-terminal — o dono de empresa que entende motores, ferramentas e mecânicos da IA".
2. Vídeos 2, 3 e 4 pelo `/explicavideo` no inemaccbot (não há CLI de terminal; avatar do Nei pelo estúdio HeyGen). Destino: lives3 e lives1. Depois colocar o embed na seção `#video` do guia (3 idiomas) e linha "🎬 Vídeo:" no README.

## Travas
- Nada de API paga. Imagens pelo Codex (assinatura).
- `PLAYBOOK.md` não existe (não há construção a repetir); o guia não linka playbook.
