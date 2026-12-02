## [V69] - 2026-12-02

### Fixed
- **Botón "🖨️ Imprimir / Guardar PDF" a veces no hacía nada en celulares** (race condition #8 de `ARQUITECTURA.md`, marcada "Conocido" desde V58):
  - Nueva función `imprimirPDF()` reemplaza el onclick inline: valida que el iframe y su `contentWindow` existan (si no, toast "genérelo de nuevo" y oculta el botón, en vez de fallo silencioso), hace `contentWindow.focus()` antes de `print()` — Chrome Android ignora `print()` de un iframe oculto sin focus previo — y ante excepción cae a `window.print()` del documento principal, aprovechando el CSS `@media print` existente que muestra solo el iframe a pantalla completa.
  - El botón naranja ahora aparece recién cuando **todas las fotos del iframe terminaron de cargar** (`img.complete` + listeners onload/onerror, con red de seguridad de 4 s), eliminando el print en blanco/incompleto por tocar el botón antes de tiempo.

### Notas técnicas
- No toca generación de documentos ni datos: `data.json` **no cambia** en este release (sigue el de V68).
- Validado: `node --check` OK · balance de llaves = 0 · smoke test Word con `python-docx` OK (generador sin cambios).
- `CACHE_NAME = 'punch-list-v69'` + `APP_VERSION = 'V69'` + `appVersionLabel` sincronizados.
