# Cronista de Bibliotecas Pessoais Digitais · ARA 5747

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5747/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5747/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Bibliotecas Pessoais Digitais logo">

**Cronista de bibliotecas pessoais digitais com linha do tempo, marcos, anotações e retrospectiva.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Cronista de bibliotecas pessoais digitais com linha do tempo, marcos, anotações e retrospectiva. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Escreva o diário de arquivo enquanto está quente: o que foi identificado, o que ficou duvidoso e a nota que você agradecerá no ano que vem.
- Biblioteca pessoal digital ganha prateleira com metadados: autor, ano, onde o arquivo mora e uma nota de leitura nas suas palavras.
- Progresso é informação, não pressão: uma semana de arquivo mais lenta é dado para o plano, e o cuidado com originais frágeis vem antes da pressa para o prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seu arquivo, nomes, datas ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:57470> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Memórias a registrar (prateleiras da biblioteca pessoal digital)** = `42.0`
- **Já registradas** = `10.5`
- **Registradas por semana** = `3.0`
- **Semanas da retrospectiva** = `10.0`

Saídas:

- **Falta registrar**: `31.5`
- **Necessário por semana**: `3.15`
- **Projeção de registradas**: `40.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5747 demo
Personal Digital Libraries Chronicler
{"agent": "ara5747", "name": "Personal Digital Libraries Chronicler", "inputs": [42.0, 10.5, 3.0, 10.0], "result": [31.5, 3.15, 40.5, 25.0]}
$ ./bin/ara5747 calculate 42.0 10.5 3.0 10.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5747","port":57470}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seu arquivo, nomes e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Arquivos pessoais e familiares ficam só neste aparelho: nomes, datas, digitalizações e notas nunca são enviados. Compartilhe só o que é seu compartilhar, com consentimento das pessoas vivas citadas. Biblioteca pessoal digital ganha prateleira com metadados: autor, ano, onde o arquivo mora e uma nota de leitura nas suas palavras.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (57xx · Memória, Arquivos & Preservação Digital).
