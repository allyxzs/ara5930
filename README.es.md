# Planificador de Ferias y Venta de la Producción · ARA 5930

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5930/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5930/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planificador de Ferias y Venta de la Producción logo">

**Planificador de feria libre y puesto de la producción.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planificador de feria libre y puesto de la producción. La demo es offline y determinista: misma entrada, misma salida, siempre.

- El plazo se vuelve un número semanal: tareas del campo restantes divididas por las semanas del plan. Ajusta el ritmo a la estación, nunca saltes la tarea de la que depende el cultivo.
- Vender bien la producción es aritmética más confianza: conoce tus costos, empaca y transporta con cuidado, registra cada día de feria y nunca prometas un precio que la estación aún no ha dado.
- El progreso es información, no presión: una semana de campo más lenta es un dato para el plan, y la estación marca el ritmo antes que cualquier plazo. Para decisiones de animales, plagas, salud o emergencia, busca un profesional calificado o servicios de emergencia.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu propiedad, animales, clientes o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:59300> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Tareas de feria y venta planificadas** = `32.0`
- **Ya hecho** = `8.0`
- **Hecho por semana** = `1.0`
- **Semanas del plan** = `7.0`

Salidas:

- **Falta hacer**: `24.0`
- **Necesario por semana**: `3.43`
- **Proyección al plazo**: `15.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara5930 demo
Fairs & Selling the Harvest Planner
{"agent": "ara5930", "name": "Fairs & Selling the Harvest Planner", "inputs": [32.0, 8.0, 1.0, 7.0], "result": [24.0, 3.43, 15.0, 25.0]}
$ ./bin/ara5930 calculate 32.0 8.0 1.0 7.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara5930","port":59300}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tu propiedad, cultivos, animales y notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo y no reemplaza a un agrónomo, veterinario o servicios de emergencia, no da recomendación agronómica o veterinaria personalizada y no promete rendimiento ni precio. Manejo animal, plagas, salud y emergencia son solo educativos. Vender bien la producción es aritmética más confianza: conoce tus costos, empaca y transporta con cuidado, registra cada día de feria y nunca prometas un precio que la estación aún no ha dado.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (59xx · Campo, Agricultura y Vida Rural).
