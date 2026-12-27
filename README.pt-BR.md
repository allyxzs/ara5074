# Curador de Graphic Novels · ARA 5074

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5074/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5074/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Curador de Graphic Novels logo">

**Curador de graphic novels com seleção comentada, critérios, rankings pessoais e recomendações locais.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Curador de graphic novels com seleção comentada, critérios, rankings pessoais e recomendações locais. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Classifique pela estante que você realmente tem: obras suas, minutos e notas neste aparelho vencem qualquer top dez global, e trechos ficam curtos e com crédito.
- Graphic novel é arquitetura: capítulos que ecoam, motivos que voltam mudados e viradas de página onde a história respira ou quebra.
- Progresso é informação, não pressão: uma semana de desenho mais lenta é dado para o plano, e o descanso de mãos, olhos e costas vem antes da pressa para o prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre suas páginas, cenas, referências ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:50740> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Itens a classificar (capítulos de graphic novels)** = `38.0`
- **Já classificados** = `9.5`
- **Classificados por semana** = `2.0`
- **Semanas de curadoria** = `10.0`

Saídas:

- **Falta classificar**: `28.5`
- **Necessário por semana**: `2.85`
- **Projeção de classificados**: `29.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5074 demo
Graphic Novels Curator
{"agent": "ara5074", "name": "Graphic Novels Curator", "inputs": [38.0, 9.5, 2.0, 10.0], "result": [28.5, 2.85, 29.5, 25.0]}
$ ./bin/ara5074 calculate 38.0 9.5 2.0 10.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5074","port":50740}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Suas páginas, cenas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho, e obras protegidas só em trechos curtos com crédito, sem redistribuir. Respeite direitos autorais: obras protegidas só em trechos curtos com crédito, sem redistribuir; desenhe e publique obra sua ou licenciada para você. Graphic novel é arquitetura: capítulos que ecoam, motivos que voltam mudados e viradas de página onde a história respira ou quebra.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (50xx · Animação, Quadrinhos & Ilustração).
