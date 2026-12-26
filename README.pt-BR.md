# Guia de Escape Room Caseiro · ARA 4578

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4578/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4578/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de Escape Room Caseiro logo">

**Guia interativo de escape room caseiro com orientações educativas, mitos e verdades e perguntas frequentes.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia interativo de escape room caseiro com orientações educativas, mitos e verdades e perguntas frequentes. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Ensine o primeiro turno, não o manual inteiro: quem chega aprende jogando, com o guia aberto ao lado do tabuleiro.
- Escape room caseiro são três boas fechaduras e uma história: teste cada pista com um amigo antes da festa e sempre tenha escada de dicas.
- Progresso é informação, não pressão: uma semana mais lenta é dado para o plano, e a mesa é para as pessoas primeiro.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus jogos ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:45780> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Temas a aprender (montagens de escape room)** = `22.0`
- **Temas já cobertos** = `5.5`
- **Temas por semana** = `1.0`
- **Semanas de estudo** = `6.0`

Saídas:

- **Temas restantes**: `16.5`
- **Necessário por semana**: `2.75`
- **Projeção de cobertos**: `11.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara4578 demo
Home Escape Room Guide
{"agent": "ara4578", "name": "Home Escape Room Guide", "inputs": [22.0, 5.5, 1.0, 6.0], "result": [16.5, 2.75, 11.5, 25.0]}
$ ./bin/ara4578 calculate 22.0 5.5 1.0 6.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara4578","port":45780}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus dados de jogo nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem apostas e sem dinheiro real, sem contas e sem rastreamento. O conteúdo de dados e sorte ensina só probabilidade e nunca recomenda aposta. Escape room caseiro são três boas fechaduras e uma história: teste cada pista com um amigo antes da festa e sempre tenha escada de dicas.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (45xx · Jogos de Tabuleiro, RPG & Jogos Analógicos).
