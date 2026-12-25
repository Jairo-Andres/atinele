# Atínele

[![CI](https://github.com/Jairo-Andres/atinele/actions/workflows/ci.yml/badge.svg)](https://github.com/Jairo-Andres/atinele/actions/workflows/ci.yml)

[Versión en español](README.md)

**A daily word game with a Colombian twist.** Inspired by Wordle, it offers six new challenges every midnight in Colombia, the same for everyone. When you finish, you copy a spoiler-free emoji grid to paste into WhatsApp. The interface is available in Spanish and English; the answers are in Spanish.

[**Play**](https://atinele.vercel.app)

| Word                                                                                                                                  | Town                                                                                                                    | Word search                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| <img src="docs/img/palabra.webp" width="260" alt="Word mode: two guesses with green, yellow and grey tiles, each with its own shape"> | <img src="docs/img/municipio.webp" width="260" alt="Town mode: search box and a map of Colombia with one dot per town"> | <img src="docs/img/sopa.webp" width="260" alt="Word search mode: a 10 by 10 grid with eight words about school supplies"> |

## The six modes

| Mode               | Challenge                                                              |
| ------------------ | ---------------------------------------------------------------------- |
| **Palabra**        | A 5-letter word in 6 tries                                             |
| **Municipio**      | A capital city: each guess shows the distance, direction and proximity |
| **Dicho**          | The missing word of a Colombian saying, with its meaning and source    |
| **Categoría**      | A word from a category such as cleaning, cooking, music or transport   |
| **Sopa de letras** | 8 themed words hidden in a 10 × 10 grid                                |
| **Crucigrama**     | 5 or 6 words with clues about Colombian culture                        |

## Highlights

- **No server, accounts or cookies.** The challenge comes from the Colombian date and progress stays in the browser.
- **Accessible.** Tiles use color, shape and text. It works with a keyboard and screen readers, and has a high-contrast mode.
- **Open data.** Towns and coordinates come from DANE's DIVIPOLA. The map is a hand-made SVG with no libraries.
- **Validated content.** A script rejects repeated or unsourced words and warns 30 days before the calendar runs out.

## Stack

TypeScript · Vite · SVG · Vitest · Playwright · axe-core (WCAG 2.1 AA) · GitHub Actions · Vercel.

120 unit tests and 210 browser runs pass on every change, in light and dark mode, in both languages, at 390 and 1280 px.

## Run it locally

Requires Node 22 or newer.

```bash
npm install
npm run dev          # http://localhost:5173
npm test             # unit tests with coverage
npm run validar      # checks answers and calendar
npm run build        # builds dist/

npx playwright install chromium   # first time only
npm run test:e2e     # browser and accessibility tests
```

More detail, in both languages: [adding content](docs/08-agregar-contenido.md), [operations and troubleshooting](docs/09-operacion.md) and [the modes in detail](docs/10-modos-en-detalle.md).

## Sources and licenses

Code is [MIT](LICENSE). Data keeps its own license, detailed in [`data/LICENCIAS.md`](data/LICENCIAS.md): the es_CO dictionary from [RLA-ES](https://github.com/sbosio/rla-es) (LGPL 3.0 or later), [DIVIPOLA](https://www.datos.gov.co/d/gdxc-w37w) from DANE (CC BY-SA 4.0; `public/datos/municipios.json` is an adaptation under the same license) and [Natural Earth](https://www.naturalearthdata.com/) (public domain). Each saying cites the publication it comes from.

Inspired by Wordle, a trademark of The New York Times Company. This project is not affiliated.

---

Built by [Jairo Sierra](https://www.linkedin.com/in/jairo-andres31-analyst) · part of his [portfolio](https://portafolio-jairo-sierra.vercel.app/?lang=en)
