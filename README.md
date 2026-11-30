# Atlas Geoespacial de Chile

Un **visor de mapas web** que funciona sin servidor: puedes abrirlo directamente en tu computadora o publicarlo con GitHub Pages. Muestra humedales urbanos y establecimientos industriales declarados, permite filtrarlos, analizarlos y descargar los resultados.

## ¿Qué muestra?

El mapa combina dos capas de datos:

| Capa | Entidades | Geometría | Fuente |
|---|---:|---|---|
| Humedales Urbanos | 107 | Polígonos | `Humedales_Urbanos.geojson` |
| Establecimientos SINADER 2024 | 9.101 | Puntos | `SINADER_Establecimientos.geojson` |

En total, **9.208 entidades** listas para explorar.

## ¿Qué puedo hacer?

- **Encender o apagar capas** desde el panel `Capas`.
- **Ver un popup** con los datos de cada humedal o establecimiento.
- **Explorar tres gráficos** (panel analítico):
  - superficie de humedales por región,
  - establecimientos por rubro,
  - tonelaje declarado por tipo de tratamiento.
- **Hacer clic en un gráfico** para filtrar el mapa, y usar **Restablecer filtros** para volver al inicio.
- **Generar áreas de influencia** con un buffer en metros, con opción de unirlas (*dissolve*).
- **Descargar** las entidades filtradas en GeoJSON o Shapefile ZIP, y el buffer en GeoJSON.
- **Cambiar de mapa base**: si falla el mapa vectorial, el visor usa automáticamente un mapa alternativo.

## ¿Cómo lo abro?

La forma más fácil es abrir el archivo `index.html` con doble clic en tu navegador. No necesitas instalar nada ni tener internet para los datos, porque están incluidos en los archivos `.data.js`.

También puede abrirse desde la dirección pública de GitHub Pages de este repositorio.

## Archivos principales

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Toda la aplicación: mapa, paneles, gráficos y lógica. |
| `Humedales_Urbanos.geojson` / `.data.js` | Datos de humedales (el `.data.js` evita usar internet). |
| `SINADER_Establecimientos.geojson` / `.data.js` | Datos de establecimientos. |
| `openspec/` | Documentación de decisiones y cambios del proyecto. |
| `README.md` | Esta presentación. |

## Tecnologías

Todo corre dentro del navegador, sin backend:

- **MapLibre GL JS** para el mapa.
- **Tailwind CSS** para los estilos.
- **Chart.js** para los gráficos.
- **Turf.js** para los buffers.
- **shp-write** para exportar Shapefile.

## Datos y precisión

Las coordenadas están en `EPSG: 4326` (longitud/latitud). Los nombres de región se normalizan automáticamente para que ambos datasets usen las mismas etiquetas. Los archivos originales no se modifican: todos los filtros y cálculos trabajan sobre copias en memoria.

---

Proyecto mantenido por **GEOJMeza**.
