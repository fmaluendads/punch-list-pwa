## [V68] - 2026-12-02

### Added
- **Listado de Asistencia en Caminata de Entrega** (solicitud GOMS): nueva sección en la app, visible solo cuando el tipo es CAMINATA DE ENTREGA.
  - Lista verificable agrupada por área (columnas Área | Titular | ✓) alimentada desde `data.json` (`asistentesCaminata`: 41 titulares, 8 áreas).
  - Selección múltiple con contador de presentes.
  - Asistente manual por área para quien no esté en la nómina — marcado con `(*)` en el documento; vive solo en ese informe (no se agrega a la base).
  - Persistencia en IDB (clave `_asistentes_idb`, patrón `_firmantes_idb`) + fallback sessionStorage; integrada a borradores (guardar/cargar) y a "Nueva inspección".
  - Tabla **LISTADO DE ASISTENCIA** (ÁREA | TITULAR, celdas de área fusionadas verticalmente) en PDF y Word con paridad estricta, encabezado repetible por página y filas sin corte (`cantSplit` / `break-inside`). Imprime **solo los presentes**, independiente de la tabla de FIRMAS. No aparece en IC ni en CAM-REC.

### Data
- `data.json`: nueva sección `asistentesCaminata` (campos `area`, `titular`, `correo`, `categoria`). Correo y categoría se almacenan para uso futuro pero **no se imprimen**. `wbsData` sin cambios (908 SS).
- ⚠️ Escalado a quien mantiene la nómina: Alejandra Pizarro Valdebenito (GOMS M.SUR) comparte correo con Nicolás Marchant (`NMarc001@codelco.cl`) en la planilla origen — probable error de copiado; se cargó verbatim.

### Fixed
- **Lista de asistentes salía vacía** aunque `data.json` traía la nómina: la base se leía vía `window.DATOS`, pero `DATOS` es un `let` top-level que no se registra en `window`, por lo que siempre devolvía `[]`. Corregido a referencia directa.
- **Mismo patrón latente desde V63**: las restauraciones WBS por `ss_id`+`empresa` en `loadConfig` y `cargarBorrador` también usaban `window.DATOS?.wbsData` (siempre `undefined`), por lo que nunca validaban contra el catálogo y caían siempre al fallback. Corregidas las 4 referencias de una vez (lección V57/V58: patrón sistemático se arregla completo).

### Notas técnicas
- Validado: `node --check` OK · balance de llaves = 0 · smoke test con `python-docx` + LibreOffice (CAM-ENT con asistentes y manual ✓; regresión: CAM-REC y CAM-ENT sin asistentes no generan la tabla ✓).
- `CACHE_NAME = 'punch-list-v68'` + `APP_VERSION = 'V68'` + `appVersionLabel` sincronizados (regla 9).
- Fuente de la nómina: `Listado de Asistentes a Caminatas 3.xlsx` (hoja "Asistencia a Caminatas").
