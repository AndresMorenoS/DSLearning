# Ruta de Datos e IA

Plan de estudio interactivo para llegar a un perfil de **ciencia de datos / ML con salida a AI engineering**, con el pensamiento lógico y analítico como eje transversal.

**Ver la página:** https://andresmorenos.github.io/DSLearning/

## Qué incluye

| Pestaña | Contenido |
|---|---|
| `#mercado` | Cifras de demanda 2025–2026, habilidades que piden las vacantes, lectura del mercado y fuentes |
| `#ruta` | 5 fases (F0–F4, 550 h) con ítems marcables, caso real y simulacro de entrevista por fase; plan semanal de la F0, bitácora de horas y exportar/importar progreso |
| `#logica` | Rutina semanal de lógica, reto del día, escalera de juegos |
| `#practica` | Banco de preguntas de entrevista con autoevaluación y tarjetas de repaso de estadística |
| `#recursos` | Libros, cursos, práctica y juegos filtrables |
| `#casos` | Banco de casos reales con tracker del portafolio |

## Cómo se guarda el avance

- **En GitHub Pages** el avance se guarda en el `localStorage` de tu navegador. Para pasarlo a otro equipo usa *Exportar / Importar progreso* en la pestaña Ruta.
- **Abierta como artifact en claude.ai** la página guarda el avance dentro de sí misma y activa el generador de retos y la revisión de respuestas con Claude.

## Estructura

Todo vive en un solo archivo, `index.html`, para que funcione igual en GitHub Pages y en claude.ai:

- `<style id="css">`: tokens de diseño (tema claro y oscuro).
- `<script type="application/json" id="state">`: estado inicial.
- `<script id="app">`: datos, cálculos, render y eventos.

### Cómo ampliar

La mayoría del contenido son arrays al inicio de `#app`:

- `PHASES`: fases e ítems de la ruta · `F0_WEEKS`: plan semanal de la F0
- `TILES`, `SKILLS_DS`, `SKILLS_AI`, `INSIGHTS`, `SOURCES`: mercado
- `RES`: recursos · `CASES`: casos reales
- `BANK`, `CATS`: retos de lógica · `IV`: preguntas de entrevista · `FC`: tarjetas de estadística

Reglas para no romper nada:

1. Conserva los ids `css`, `state` y `app`, y no edites la constante `HEAD` sin cambiar también el `<head>` real.
2. No renombres ni borres ids de ítems, casos, preguntas o tarjetas: se perdería el avance guardado. Para agregar, usa ids nuevos.
3. Escapa todo texto dinámico con `esc()`.
4. Nunca escribas `</script>` literal dentro de `#app` (usa `'<\/script>'`).
5. Usa los tokens de color (`--ink`, `--accent`, etc.), no colores fijos.
6. Toda cifra de mercado nueva necesita una fuente en `SOURCES`.

### Probar en local

Abre `index.html` en el navegador. Para revisar la sintaxis del script:

```bash
node -e "const h=require('fs').readFileSync('index.html','utf8');const m=h.match(/<script id=\"app\">([\s\S]*?)<\/script>/);require('fs').writeFileSync('app.check.js',m[1])" && node --check app.check.js && rm app.check.js
```
