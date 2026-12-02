## [V70] - 2026-12-02

### Fixed
- **Botón "🖨️ Imprimir / Guardar PDF" en Android (definitivo)**: Chrome Android **no soporta `print()` sobre iframes** — lo ignora en silencio, sin lanzar excepción, por lo que ni el focus de V69 ni su fallback por try/catch podían dispararse. En Android `imprimirPDF()` ahora abre el informe en una **pestaña propia** (`window.open` + `document.write` del HTML ya generado, guardado en `_pdfHtmlActual`) y dispara `print()` ahí, donde Chrome sí muestra el diálogo de imprimir/guardar PDF. Si el diálogo no salta automáticamente (según cómo corra la PWA instalada), el informe queda visible en la pestaña y se guarda desde ⋮ → Compartir → Imprimir — se acabó el botón que no hace nada. En escritorio se mantiene el mecanismo V69 (iframe + focus + print), que funciona bien.
- Casos cubiertos con toast explícito: HTML ya no disponible (regenerar), ventana emergente bloqueada, iframe destruido.

### Notas técnicas
- `_pdfHtmlActual` se setea al generar el PDF y se limpia en "Nueva inspección".
- `data.json` **no cambia** (sigue el de V68).
- Validado: `node --check` OK · balance de llaves = 0 · test funcional de las 5 ramas de `imprimirPDF()` (Android OK / popup bloqueado / sin HTML / escritorio OK / iframe ausente) · generador Word sin cambios.
- `CACHE_NAME = 'punch-list-v70'` + `APP_VERSION = 'V70'` + `appVersionLabel` sincronizados.
