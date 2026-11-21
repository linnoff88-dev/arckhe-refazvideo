# refazvideo

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![refazvideo](guia/assets/banner.jpg)](https://inematds.github.io/refazvideo/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

O refazvideo Ã© um passo a passo, com ferramentas prontas, para um agente de IA (Claude Code ou Codex) refazer um vÃ­deo que vocÃª achou bom como um vÃ­deo explicativo seu, em portuguÃªs. Serve para quem produz conteÃºdo e quer explicar um assunto novo sem gravar a si mesmo. VocÃª entrega o assunto e o link; o agente baixa, transcreve, escreve um roteiro novo, mostra uma prÃ©via e sÃ³ gera o avatar depois do seu "pode fazer". Para usar, precisa do motor explicavideos, de uma conta HeyGen com o seu avatar e de uma mÃ¡quina com GPU.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/refazvideo/guia/**

---

Refaz um vÃ­deo de referÃªncia como **vÃ­deo explicativo em portuguÃªs**, com o avatar e a voz do
apresentador (HeyGen), as telas reais da referÃªncia com destaques sincronizados Ã  fala e animaÃ§Ãµes.

**Como usar:** abra o Claude Code (ou Codex) nesta pasta e peÃ§a:

> FaÃ§a um vÃ­deo novo. Assunto: \<tema\>. ReferÃªncia: \<URL do vÃ­deo\>. NÃ£o citar: \<autor\>. Entrega: bot v3.

O agente segue o `AGENTS.md`: baixa e transcreve a referÃªncia, escolhe os prints, escreve a **chamada** (a dor ou o
desejo de quem assiste nos primeiros segundos, o nome do mÃ©todo, o fecho com pergunta; v1.6.1) e o roteiro,
mostra um storyboard para aprovaÃ§Ã£o, gera o avatar no HeyGen **sÃ³ depois do "pode fazer"**, renderiza,
confere quadros e entrega (Telegram e/ou YouTube). O formulÃ¡rio do pedido estÃ¡ em `modelos/pedido.md`.

## ConteÃºdo

| pasta | o quÃª |
|---|---|
| `AGENTS.md` | o passo a passo que o agente segue (regras, comandos, critÃ©rios de pronto) |
| `LICOES.md` | o que jÃ¡ quebrou e a proteÃ§Ã£o para cada caso |
| `modelos/` | pedido, configs v1/v2 do explicavideos |
| `ferramentas/` | folhas de quadros, preparo de print (cobrir rosto, pad), validaÃ§Ã£o do visual, storyboard, download dos blocos HeyGen pelo estÃºdio, envio pelo bot v3 |
| `exemplos/decisions-jev/` | caso real: roteiro, visual dos 2 blocos, comandos rodados ([vÃ­deo publicado](https://www.youtube.com/watch?v=O2061m5FG_I)) |

## PrÃ©-requisitos

- [`explicavideos`](https://github.com/inematds/explicavideos) (motor de render, HyperFrames 0.8.77) e `inemavox` (download/transcriÃ§Ã£o).
- Conta HeyGen com avatar prÃ³prio, logada num perfil de navegador (`heygen-studio.mjs` usa o estÃºdio, nÃ£o a API).
- `ffmpeg`, Python 3 com Pillow, Node 20+. Opcional: bot Telegram (openpcbotv3) e `yt-pubx`.

Os caminhos de exemplo sÃ£o os da mÃ¡quina do INEMA (`/home/nmaldaner/...`); troque pelos seus.

## Uso responsÃ¡vel

Use referÃªncias que vocÃª pode reaproveitar. O vÃ­deo novo Ã© uma explicaÃ§Ã£o prÃ³pria, com roteiro reescrito;
nÃ£o reproduza o vÃ­deo original nem mostre o rosto de quem o apresentou.

Projetos e cursos gratuitos: https://inema.club

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>