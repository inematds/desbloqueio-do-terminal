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

## Falta (nesta ordem)
1. Conferir imagens (`quem-gerente`, `quem-executivo`, `banner-en/es`, `banner-grade-en/es`); olhar texto de cada banner.
2. `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ~/projetos/desbloqueio-do-terminal` até PRONTO; prints 1366 e 420 px ao lado do modelo `confere-link`.
3. Revisor independente (`Agent` general-purpose novo, modelo em `~/.claude/runbooks/revisor-independente.md`); registrar com `revisor-nota.py`.
4. Publicar: repo `inematds/desbloqueio-do-terminal` (público, Pages via Actions; autor inematds), card no portal (`atualiza-portal`). Repo público = confirmar com o Nei.
5. Vídeos 2, 3 e 4 pelo `/explicavideo` no inemaccbot (não há CLI de terminal; avatar do Nei pelo estúdio HeyGen). Destino: lives3 e lives1. Depois colocar o embed na seção `#video` do guia (3 idiomas) e linha "🎬 Vídeo:" no README.

## Travas
- Nada de API paga. Imagens pelo Codex (assinatura). Repo público só com OK do Nei.
- `PLAYBOOK.md` não existe (não há construção a repetir); o guia não linka playbook.
