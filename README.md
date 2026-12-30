# Recursos de Solución Climática

Repositorio público con los manuales técnicos de libre descarga de [Solución Climática](https://solucionclimatica.com). Los documentos están sueltos (sin ZIP), con nombres descriptivos y ordenados por categoría.

Sitio publicado: https://ivox24.github.io/recursos-solucion-climatica/

La página de recursos del sitio web enlaza estos archivos y ofrece un botón de vista previa para abrir cada documento en el navegador sin descargarlo.

## Contenido

- `catalogo.json`: catálogo con título, descripción, categoría, ruta, tamaño, páginas, tipo y URLs de cada documento.
- `index.html`: listado simple de todos los documentos.
- Una carpeta por categoría:
  - `refrigeracion-y-aire-acondicionado/`: Refrigeración y aire acondicionado (51 documentos)
  - `chillers-y-torres-de-enfriamiento/`: Chillers y torres de enfriamiento (6 documentos)
  - `calefaccion-y-gas/`: Calefacción y gas (33 documentos)
  - `energia-solar-y-energias-renovables/`: Energía solar y energías renovables (24 documentos)
  - `mantenimiento-hvac/`: Mantenimiento HVAC (5 documentos)
  - `termodinamica/`: Termodinámica (2 documentos)

Los archivos `.doc`, `.docx` y `.ppt` se conservan en su formato original y tienen al lado una copia en PDF con el mismo nombre, para poder verlos en el navegador. Esa copia figura en `vistaPrevia` y `urlVistaPrevia` del catálogo.

## Campos de catalogo.json

| Campo | Descripción |
|---|---|
| slug | Identificador único del documento |
| titulo | Título descriptivo |
| descripcion | Descripción en español para SEO |
| categoria | Categoría del documento |
| archivo | Ruta del archivo dentro del repositorio |
| tamanoBytes | Tamaño en bytes |
| paginas | Cantidad de páginas (en Word y PowerPoint, las de la copia PDF) |
| tipo | pdf, doc, docx o ppt |
| url | URL pública del archivo en GitHub Pages |
| urlVistaPrevia | URL del PDF que se puede ver en el navegador |
| vistaPrevia | Ruta de la copia PDF, solo para archivos Word y PowerPoint |
| urlVieja | Dirección del PDF en el sitio WordPress anterior, si existía allí |
