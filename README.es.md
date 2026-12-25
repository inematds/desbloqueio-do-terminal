# Desbloqueo de la Terminal

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Desbloqueo de la Terminal](guia/assets/banner-es.jpg)](https://inematds.github.io/desbloqueio-do-terminal/guia/es/)

## Qué es

Ya usas ChatGPT y Claude, pero nada funciona solo: todo espera a que abras el chat. Este proyecto es una página para dueños, gerentes y ejecutivos que quieren entender el "taller" de la IA: los **motores** (modelos de IA), las **herramientas** (terminal, APIs y MCP) y los **mecánicos** (agentes de IA). Da la visión de quien dirige el taller, no de quien repara, y usa la escalera de autonomía de 5 peldaños (AL1 a AL5) para decir en qué peldaño está cada tarea. Es gratis, es solo leer y solo necesita una IA de chat para probar el pedido de la página.

## 📖 Guía de uso

Guía completa (página explicativa): **https://inematds.github.io/desbloqueio-do-terminal/guia/es/**

## Pedido para pegar en tu IA

El pedido completo está en la sección "En la práctica" de la guía.

## Cuánto cuesta

La guía, la instrucción y los videos son gratuitos. Para probar la instrucción, necesitas acceso a un chat con IA, como Claude o ChatGPT. Si es de pago, sirve el plan que ya tienes: revisa el precio en el sitio oficial. El kit no cobra por uso.

- **🧠 IA:** Explica el taller, te pregunta por 5 tareas tuyas, te dice en qué peldaño está cada una y hace un resumen. La conversación consume el límite de tu plan.
- **⚙️ Programa, sin IA:** La página se abre en el navegador, sin instalar nada. Leer, copiar la instrucción y ver los videos no consume IA.

## Qué incluye el kit

Este kit te ayuda a descubrir en qué peldaño de autonomía está cada tarea de tu negocio y a decidir qué delegar a la IA. Para eso, recibes lo siguiente:

**Las piezas principales**

- **[Instrucción para pegar en tu IA](guia/index.html)**: te pide cinco tareas reales de tu negocio y le indica a la IA que te diga en qué peldaño está cada una, cuál es el siguiente y qué falta para llegar ahí.
- **[Escalera de 5 peldaños](guia/index.html)**: muestra qué haces tú y qué hace la IA en cada peldaño, desde hacerlo todo por tu cuenta hasta que la IA trabaja sola.
- **[Mapa del taller de IA](guia/index.html)**: explica y compara los motores (modelos de IA), las herramientas (que conectan la IA con tu trabajo) y los mecánicos (agentes de IA).

**Qué más incluye**

- **[Instrucción en inglés y español](guia/en/index.html)**: incluye la misma instrucción lista para copiar en dos idiomas más, junto con la página traducida.
- **[Videos del proyecto](guia/videos.json)**: reúne un video explicativo y un video corto, ambos en portugués, para que los veas en la misma página.

---

## El proceso, de principio a fin

1. 🧠 **Fuente**: un video de Nei (charla tras la inmersión con ejecutivos), recibido por inemavox y transcrito en `fonte/transcript.txt` (en portugués).
2. 🧠 **Dirección**: público de ejecutivos, gerentes y dueños; analogía del taller; escalera AL1 a AL5 (kit `niveis-autonomia`).
3. 🤖 **Página**: `novo-guia.py` arma `guia/index.html` (PT), `guia/en/` y `guia/es/` desde `corpo.pt.html`; banners y fotos con Codex.
4. ⚙️ **Revisión**: `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py .` hasta LISTO; revisor independiente.
5. ⚙️ **Publicación**: commit y push; Pages publica con GitHub Actions.
6. 🤖 **Videos** (reel, explicativo de la propuesta y promoción corta) con `/explicavideo` en inemaccbot, en los canales lives3 y lives1.

## Instalación técnica

No hay nada que instalar: es una página estática (`guia/index.html`, sin build). Fuente y guion: `fonte/`, `roteiro.md`. Estado y próximos pasos: `CONTINUAR.md`.
