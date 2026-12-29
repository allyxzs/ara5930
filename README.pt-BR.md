# Planejador de Feiras e Venda da Produção · ARA 5930

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5930/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5930/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Feiras e Venda da Produção logo">

**Planejador de feira livre e banca da produção.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planejador de feira livre e banca da produção. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Prazo vira número semanal: tarefas do campo restantes divididas pelas semanas do plano. Ajuste o ritmo à estação, nunca pule a tarefa da qual a cultura depende.
- Vender bem a produção é aritmética mais confiança: conheça seus custos, embale e transporte com cuidado, registre cada dia de feira e nunca prometa preço que a estação ainda não deu.
- Progresso é informação, não pressão: uma semana de campo mais lenta é dado para o plano, e a estação dita o ritmo antes de qualquer prazo. Para decisões de animais, pragas, saúde ou emergência, procure profissional habilitado ou serviços de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre sua propriedade, animais, clientes ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:59300> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Tarefas de feira e venda planejadas** = `32.0`
- **Já feito** = `8.0`
- **Feito por semana** = `1.0`
- **Semanas do plano** = `7.0`

Saídas:

- **Falta fazer**: `24.0`
- **Necessário por semana**: `3.43`
- **Projeção no prazo**: `15.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5930 demo
Fairs & Selling the Harvest Planner
{"agent": "ara5930", "name": "Fairs & Selling the Harvest Planner", "inputs": [32.0, 8.0, 1.0, 7.0], "result": [24.0, 3.43, 15.0, 25.0]}
$ ./bin/ara5930 calculate 32.0 8.0 1.0 7.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5930","port":59300}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Sua propriedade, culturas, animais e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e não substitui agrônomo, veterinário ou serviços de emergência, não dá recomendação agronômica ou veterinária personalizada e não promete produtividade nem preço. Manejo animal, pragas, saúde e emergência são só educativos. Vender bem a produção é aritmética mais confiança: conheça seus custos, embale e transporte com cuidado, registre cada dia de feira e nunca prometa preço que a estação ainda não deu.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (59xx · Campo, Agricultura & Vida Rural).
