# Atínele

[![CI](https://github.com/Jairo-Andres/atinele/actions/workflows/ci.yml/badge.svg)](https://github.com/Jairo-Andres/atinele/actions/workflows/ci.yml)
[![Licencia MIT](https://img.shields.io/badge/licencia-MIT-1A7F37)](LICENSE)

**La palabra del día, a la colombiana.** Un juego diario inspirado en Wordle, con seis retos nuevos cada medianoche, iguales para todos. Al terminar copias una cuadrícula de emojis sin spoilers para pegarla en WhatsApp.

[**Jugar**](https://atinele.vercel.app) · [English](README.en.md)

| Palabra                                                                                                                                            | Municipio                                                                                                                    | Sopa de letras                                                                                                                      |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| <img src="docs/img/palabra.webp" width="260" alt="Modo Palabra: dos intentos con fichas verdes, amarillas y grises, cada una con su propia forma"> | <img src="docs/img/municipio.webp" width="260" alt="Modo Municipio: buscador y mapa de Colombia con un punto por municipio"> | <img src="docs/img/sopa.webp" width="260" alt="Modo Sopa de letras: rejilla de 10 por 10 con ocho palabras sobre útiles escolares"> |

## Los seis modos

| Modo               | Reto                                                                                           |
| ------------------ | ---------------------------------------------------------------------------------------------- |
| **Palabra**        | Una palabra de 5 letras en 6 intentos                                                          |
| **Municipio**      | Una capital: cada intento dice a cuántos kilómetros está, hacia dónde y qué tan cerca          |
| **Dicho**          | La palabra que falta en un dicho colombiano, con su significado y la publicación de donde sale |
| **Categoría**      | Una palabra sobre aseo, cocina, música, transporte y otros temas                               |
| **Sopa de letras** | 8 palabras de un tema en una rejilla de 10 × 10                                                |
| **Crucigrama**     | 5 o 6 palabras con pistas de cultura colombiana                                                |

También lleva estadísticas, racha y una clasificación entre quienes juegan en el mismo navegador.

## Qué tiene de interesante

- **Sin servidor, sin cuentas y sin cookies.** El reto sale de la fecha de Colombia y el progreso se queda en el navegador.
- **Accesible.** Las fichas usan color, forma y texto; se juega con teclado o con lector de pantalla, y hay un modo de alto contraste.
- **Datos abiertos.** Los municipios y sus coordenadas vienen de DIVIPOLA, del DANE. El mapa es un SVG propio, sin librerías.
- **Contenido con fuente.** Un validador rechaza palabras repetidas o sin fuente, y avisa 30 días antes de que se acabe el calendario.

## Cómo funciona

```mermaid
flowchart LR
    J["data/contenido<br/>palabras, dichos, pistas"] --> C["npm run calendario<br/>arma rejillas con semilla fija"]
    C --> V{"npm run validar"}
    V -->|correcto| B["Build de Vite<br/>calendario ofuscado"]
    B --> N[Navegador]
    F["Fecha de Colombia"] --> N
    N --> L[("localStorage<br/>racha y estadísticas")]
```

El calendario se ofusca para que nadie vea la respuesta por accidente. No es una medida de seguridad: el sitio es estático.

## Tecnologías

| Parte           | Con qué                                                          |
| --------------- | ---------------------------------------------------------------- |
| Interfaz        | TypeScript · Vite · SVG · CSS propio, sin framework              |
| Calidad         | Vitest · Playwright · axe-core (WCAG 2.1 AA) · ESLint · Prettier |
| Datos           | DIVIPOLA (DANE) · diccionario es_CO de RLA-ES · Natural Earth    |
| Infraestructura | GitHub Actions · Vercel                                          |

**120 pruebas unitarias y 210 ejecuciones en navegador** pasan en cada cambio: claro y oscuro, español e inglés, a 390 y 1280 px.

## Correrlo en local

Requisitos: Node 22 o superior.

```bash
npm install
npm run dev          # http://localhost:5173
npm test             # pruebas unitarias con cobertura
npm run validar      # revisa respuestas y calendario
npm run build        # genera dist/

npx playwright install chromium   # solo la primera vez
npm run test:e2e     # navegador y accesibilidad
```

## Estructura

```
src/juego/        reglas de cada modo, sin tocar la pantalla
src/modos/        interfaz de cada modo
src/ui/           teclado, diálogos y avisos
data/contenido/   palabras, dichos, pistas y calendario
scripts/          generar calendario, mapa y listas; validar contenido
tests/            unitarias y de navegador
```

## Documentación

- **Para usar el repo:** [agregar contenido](docs/08-agregar-contenido.md) · [operación y fallos frecuentes](docs/09-operacion.md) · [los modos en detalle](docs/10-modos-en-detalle.md)
- **Diseño:** [índice de documentos](docs/README.md), con reglas, arquitectura, accesibilidad y pruebas

## Fuentes y licencias

El código es [MIT](LICENSE). Los datos conservan su propia licencia, con el detalle en [`data/LICENCIAS.md`](data/LICENCIAS.md):

- **Palabras válidas:** diccionario es_CO de [RLA-ES](https://github.com/sbosio/rla-es), LGPL 3.0 o posterior.
- **Municipios:** DANE, [DIVIPOLA](https://www.datos.gov.co/d/gdxc-w37w), CC BY-SA 4.0. `public/datos/municipios.json` es una adaptación y se comparte con la misma licencia.
- **Mapa:** [Natural Earth](https://www.naturalearthdata.com/), dominio público.
- **Dichos:** cada uno cita la publicación donde aparece. Los significados y las pistas son textos propios.

Inspirado en Wordle, marca de The New York Times Company. Este proyecto no está afiliado.

---

Hecho por [Jairo Sierra](https://www.linkedin.com/in/jairo-andres31-analyst) · parte de su [portafolio](https://portafolio-jairo-sierra.vercel.app)
