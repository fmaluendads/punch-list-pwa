## [V71] - 2026-12-02

### Fixed
- **Botón "Imprimir / Guardar PDF" en celulares (solución definitiva, iPhone incluido)**. Diagnóstico final: en móviles no existe un `print()` confiable — Chrome Android ignora `print()` sobre iframes sin lanzar error, y **iOS instalado como app (PWA standalone) no soporta `window.print()` en absoluto** (limitación de Apple). Dos intentos previos (V69 focus+print; V70 pestaña con `document.write`, solo-Android y nunca desplegado — absorbido por este release) no cubrían el caso real del equipo: mayoría iPhone.
- Comportamiento V71:
  - **PC**: sin cambios — botón "🖨️ Imprimir / Guardar PDF", iframe + focus + print (funciona, confirmado).
  - **Celulares (iPhone/iPad/Android)**: el botón pasa a "👁️ Ver informe" y abre el informe **visible** en Safari/pestaña nueva vía blob URL — vista preliminar real que antes no existía (el iframe siempre fue oculto). En Android además intenta el diálogo de imprimir directo; en iOS el toast guía: **Compartir → Imprimir (o Guardar en Archivos)** para obtener el PDF, el único camino que permite iOS.
  - Detección: UA Android/iPhone/iPad/iPod + caso iPad moderno (se reporta Macintosh pero con pantalla táctil).
  - Toasts explícitos para cada falla posible: informe no disponible, ventana emergente bloqueada.

### Notas técnicas
- `_pdfHtmlActual` guarda el HTML del último informe generado (se setea en `generatePDF`, se limpia en "Nueva inspección"); el blob URL se libera a los 60 s.
- `data.json` **no cambia** (sigue el de V68).
- Validado: `node --check` OK · balance de llaves = 0 · test funcional de 6 ramas (iOS abre sin print, Android abre + print, popup bloqueado, sin informe, PC iframe, iPad Mac+touch) · generador Word sin cambios.
- `CACHE_NAME = 'punch-list-v71'` + `APP_VERSION = 'V71'` + `appVersionLabel` sincronizados.
- V70 quedó como build interno no publicado (consumió el número, versionado sigue secuencial): **no subir V70** — del V69 desplegado se pasa directo a V71.
