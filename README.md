# Desbloqueio do terminal

Tese do Nei (fala de 83 s após a imersão com executivos): quem sair do chat para o terminal, e do terminal para os agentes, vai explodir com IA. O chat sozinho não torna nada automático nem independente.

## O processo, do início ao fim

1. 🧠 **Fonte**: vídeo enviado pelo Nei (28,2 MB, acima do limite do Telegram), recebido pelo inemavox (job `d783cbcf`).
2. ⚙️ **Transcrição**: `cd ~/projetos/inemavox && python3 transcrever_v1.py --in jobs/uploads/4f582ab9_20261215_122444.mp4 --outdir fonte --whisper-model large-v3` → `fonte/transcript.txt|srt|json`.
3. 🧠 **Roteiro e chamada**: `roteiro.md` (bloco CHAMADA do inema-design, fala de 1 bloco, cenas).
4. 🤖 **Vídeo**: no chat do inemaccbot, `/explicavideo <assunto> | sombra` para conferir o plano, depois sem `| sombra`. Fases: ficha, avatar (estúdio HeyGen, assinatura), visual v2, entrega.
5. ⚙️ **Publicação**: canal definido pelo Nei (fila do lives); link no inemaytbot.
6. 🧠 **Guia e portal** (depois do vídeo): `guia/index.html` em PT/EN/ES e card no portal.

## Estado

- Feito: fonte, transcrição, roteiro.
- Falta: gerar o vídeo (passo 4), escolher o canal, guia.

Visões: Roadmap (este README) · Playbook (não há construção a repetir ainda) · Kit (este repo).
