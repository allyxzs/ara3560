# Fotografía analógica · Planificador de sesión · ARA 3560

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planifica una sesión de fotogramas de película: tiempo total con margen, fotogramas por configuración y ritmo.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planifica una sesión de fotogramas de película: tiempo total con margen, fotogramas por configuración y ritmo. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Planifica configuraciones, no solo fotogramas: cambiar luz y lugar consume el reloj.
- El margen es para la foto que no esperabas; protégelo.
- Los fotogramas por hora dicen si el plan es tranquilo o frenético.
- Termina la lista con un fotograma hecho solo para ti.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:35600> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Fotogramas planificados** = `36.0`
- **Configuraciones / escenas** = `6.0`
- **Minutos por configuración** = `10.0`
- **Margen (%)** = `10.0`

Salidas:

- **Minutos de sesión (con margen)**: `66.0`
- **Fotogramas por configuración**: `6.0`
- **Minutos de margen**: `6.0`
- **Fotogramas por hora**: `32.73`

```console
$ ./bin/ara3560 demo
Film Photography Shoot Planner
{"agent": "ara3560", "name": "Film Photography Shoot Planner", "inputs": [36.0, 6.0, 10.0, 10.0], "result": [66.0, 6.0, 6.0, 32.73]}
$ ./bin/ara3560 calculate 36.0 6.0 10.0 10.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3560","port":35600}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no fotómetro: la matemática de exposición es exacta para el modelo (EV, pasos, pares equivalentes), pero la escena real, la medición y el gusto deciden el fotograma. Almacenamiento e impresión son estimaciones: verifica copias e impresiones de prueba. Tus fotos nunca salen de esta máquina.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (35xx · Photography, Light & Image).
