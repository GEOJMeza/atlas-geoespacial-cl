# Tasks

## 1. Contenido e interacción del popup

- [x] 1.1 Definir la plantilla del popup con los cinco atributos aprobados en el orden `nombre_humedal` → `comuna` · `region` → `ha` → `proceso_humedal_urbano`; verificar que no se renderiza ninguna otra propiedad del feature.
- [x] 1.2 Formatear `ha` con `Intl.NumberFormat("es-CL", { maximumFractionDigits: 2 })` y sufijo `ha`; verificar con un valor del dataset que se muestra, por ejemplo, `21,91 ha`.
- [x] 1.3 Crear un `maplibregl.Popup` reutilizable con botón de cierre y `maxWidth` acotado; verificar que un segundo clic reemplaza el popup anterior y que el clic en zona vacía lo cierra.
- [x] 1.4 Registrar un único manejador `click` en el mapa que consulte las subcapas `fill`, `line` y `circle` con `queryRenderedFeatures`; verificar que tras forzar un fallback sigue abriendo el popup sin duplicados.

## 2. Integración visual y verificación

- [x] 2.1 Aplicar al popup las clases visuales del panel flotante (`bg-white/95`, `rounded-xl`, `shadow-lg`, `ring-1 ring-slate-200`, textos `text-slate-*`); verificar que no se añaden dependencias ni CSS externo.
- [x] 2.2 Abrir un popup y comprobar que el panel de capas y la leyenda mantienen su posición, colapso y visibilidad, sin barras de desplazamiento.
- [x] 2.3 Seleccionar un humedal `Municipal` y otro `de Oficio`; verificar en cada caso los cinco atributos y la etiqueta de categoría correcta.
- [x] 2.4 Confirmar que no aparecen `objectid`, `cod_humedal`, `srid`, `resolucion`, `url_res_bcn` ni `url_simbio` en el contenido del popup.
- [x] 2.5 Redimensionar la ventana con el popup abierto y verificar que permanece dentro del viewport o se cierra sin desbordar ni generar scroll, sin errores en consola.
