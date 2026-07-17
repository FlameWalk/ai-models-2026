# Panel Global de Modelos de IA — 2026

> Comparativa exhaustiva de modelos de inteligencia artificial. 50+ modelos, 12 benchmarks interactivos, radar charts, scatter plots, recomendaciones por caso de uso, **historia de la IA** y **artículos generados por IA**.

**Creado por Daniel Rosario — Creador de contenido y Divulgador de IA**

---

## ✨ Qué es

Un panel de referencia de una sola página para comparar los modelos de IA más relevantes de 2026. No requiere build ni frameworks: usa HTML, CSS y JavaScript vanilla, con Google Fonts como mejora visual opcional. Ideal para GitHub Pages y funcional con fuentes del sistema cuando no hay conexión.

## 🧩 Secciones

1. **Ranking** — tabla compuesta (LMS Score, GPQA, SWE-bench, HLE…) con orden, búsqueda y filtros.
2. **Scatter Plot** — inteligencia vs. velocidad/coste, burbujas por contexto.
3. **Benchmarks** — HLE, SWE-bench, GPQA, AutoBench, OSWorld, BrowseComp, Terminal-Bench, velocidad.
4. **Multimodal** — capacidades de entrada y generación por modelo.
5. **Coding** — líderes en SWE-bench y análisis.
6. **Razonamiento** — GPQA Diamond y Humanity's Last Exam.
7. **Agentic** — radar charts de planificación, tool use, memoria, seguridad y autonomía.
8. **Comparar** — hasta 3 modelos lado a lado.
9. **Recomendador** — sugerencias por caso de uso.
10. **Precios** — comparativa de coste por millón de tokens.
11. **Fichas** — especificaciones detalladas de cada modelo.
12. **Historia de la IA** — timeline interactiva de 23 hitos (1943 → 2026).
13. **Impulsado por IA** — artículos (análisis, debates, novedades, investigación) generados por IA y curados por Daniel Rosario.
14. **Análisis** — conclusiones estratégicas.

## 🌍 Internacionalización

- 🇪🇸 **Español** (por defecto) y 🇬🇧 **English**.
- Selector de idioma en la barra superior (tecla `L`).
- Preferencia recordada en `localStorage`.

## ⌨️ Atajos

`1`–`0`, `-`, `=` pestañas de datos · `H` Historia · `A` Artículos · `L` idioma · `T` tema · `/` buscar · `?` atajos · `Esc` cerrar.

## 🚀 Despliegue

Copia `index.html` a cualquier hosting estático (GitHub Pages, Netlify, tu propio servidor). No requiere build.

```bash
# GitHub Pages: sitúa index.html en la raíz de la rama publicadora (gh-pages o /docs).
```

## 🎨 Características

- 🌓 Tema claro/oscuro (recordado).
- ⚡ Sin proceso de build, carga directa y canvas animado optimizado.
- ♿ Accesible: skip-link, pestañas ARIA, navegación con flechas, modales con control de foco, tablas etiquetadas y `prefers-reduced-motion`.
- 📱 Responsive completo (móvil → 4K).
- 🔍 SEO + datos estructurados JSON-LD.
- 🖨️ Estilos de impresión.
- 📤 Exportar CSV y compartir en redes.

## 📂 Archivos

| Archivo | Descripción |
|---|---|
| `index.html` | Aplicación completa (todo en uno). |
| `manifest.webmanifest` | Manifest PWA (instalable). |
| `favicon.svg` | Icono vectorial. |
| `README.md` | Este documento. |

## ⚠️ Nota sobre los datos y los artículos

Los datos de modelos provienen de fuentes públicas y benchmarks (LMS Stats, Vellum, HLE, SWE-bench, GPQA, AutoBench, OSWorld, BrowseComp, Terminal-Bench). Estas evaluaciones usan metodologías y fechas diferentes, por lo que sus cifras no deben interpretarse como una única prueba comparable. La edición publicada indica explícitamente su fecha de revisión y usa `—` cuando no hay un resultado público verificable.

Los artículos de la sección **Impulsado por IA** son redactados y sintetizados por modelos de IA bajo supervisión editorial de Daniel Rosario; verifica siempre las fuentes originales.

## 📄 Licencia

Uso libre para divulgación y referencia, con atribución a **Daniel Rosario**.
