# Cuare Limitada · Inventario

Inventario de equipos (impresoras, monitores, tóner y cartuchos) con fichas técnicas, QR y descargas de Excel.

- `index.html`: la app completa, página estática sin compilación.
- `data.json`: copia de los datos del inventario.

Dentro de Claude la app usa la base de datos en línea y permite editar. Fuera de Claude (por ejemplo en Vercel) lee `data.json` en solo lectura: buscar, filtrar, ver fichas técnicas y descargar Excel. Para actualizar la versión pública, reemplaza `data.json`.

## Publicar en Vercel

Add New → Project → importar este repositorio → Framework preset "Other", sin build → Deploy.
