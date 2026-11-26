ï»¿# refazvideo

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![refazvideo](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O refazvideo êÂ© um passo a passo, com ferramentas prontas, para um agente de IA (Claude Code ou Codex) refazer um vêÂ­deo que vocêÂª achou bom como um vêÂ­deo explicativo seu, em portuguêÂªs. Serve para quem produz conteêÂºdo e quer explicar um assunto novo sem gravar a si mesmo. VocêÂª entrega o assunto e o link; o agente baixa, transcreve, escreve um roteiro novo, mostra uma prêÂ©via e sêÂ³ gera o avatar depois do seu "pode fazer". Para usar, precisa do motor explicavideos, de uma conta HeyGen com o seu avatar e de uma mêÂ¡quina com GPU.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

---

Refaz um vêÂ­deo de referêÂªncia como **vêÂ­deo explicativo em portuguêÂªs**, com o avatar e a voz do
apresentador (HeyGen), as telas reais da referêÂªncia com destaques sincronizados êÂ  fala e animaêÂ§êÂµes.

**Como usar:** abra o Claude Code (ou Codex) nesta pasta e peêÂ§a:

> FaêÂ§a um vêÂ­deo novo. Assunto: \<tema\>. ReferêÂªncia: \<URL do vêÂ­deo\>. NêÂ£o citar: \<autor\>. Entrega: bot v3.

O agente segue o `AGENTS.md`: baixa e transcreve a referêÂªncia, escolhe os prints, escreve a **chamada** (a dor ou o
desejo de quem assiste nos primeiros segundos, o nome do mêÂ©todo, o fecho com pergunta; v1.6.1) e o roteiro,
mostra um storyboard para aprovaêÂ§êÂ£o, gera o avatar no HeyGen **sêÂ³ depois do "pode fazer"**, renderiza,
confere quadros e entrega (Telegram e/ou YouTube). O formulêÂ¡rio do pedido estêÂ¡ em `modelos/pedido.md`.

## ConteêÂºdo

| pasta | o quêÂª |
|---|---|
| `AGENTS.md` | o passo a passo que o agente segue (regras, comandos, critêÂ©rios de pronto) |
| `LICOES.md` | o que jêÂ¡ quebrou e a proteêÂ§êÂ£o para cada caso |
| `modelos/` | pedido, configs v1/v2 do explicavideos |
| `ferramentas/` | folhas de quadros, preparo de print (cobrir rosto, pad), validaêÂ§êÂ£o do visual, storyboard, download dos blocos HeyGen pelo estêÂºdio, envio pelo bot v3 |
| `exemplos/decisions-jev/` | caso real: roteiro, visual dos 2 blocos, comandos rodados ([vêÂ­deo publicado](https://www.youtube.com/watch?v=O2061m5FG_I)) |

## PrêÂ©-requisitos

- [`explicavideos`](https://github.com/linnoff88-dev/explicavideos) (motor de render, HyperFrames 0.8.77) e `ARCKHÉvox` (download/transcriêÂ§êÂ£o).
- Conta HeyGen com avatar prêÂ³prio, logada num perfil de navegador (`heygen-studio.mjs` usa o estêÂºdio, nêÂ£o a API).
- `ffmpeg`, Python 3 com Pillow, Node 20+. Opcional: bot Telegram (openpcbotv3) e `yt-pubx`.

Os caminhos de exemplo sêÂ£o os da mêÂ¡quina do ARCKHÉ (`/home/nmaldaner/...`); troque pelos seus.

## Uso responsêÂ¡vel

Use referêÂªncias que vocêÂª pode reaproveitar. O vêÂ­deo novo êÂ© uma explicaêÂ§êÂ£o prêÂ³pria, com roteiro reescrito;
nêÂ£o reproduza o vêÂ­deo original nem mostre o rosto de quem o apresentou.

Projetos e cursos gratuitos: https://ARCKHÉ AI

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>