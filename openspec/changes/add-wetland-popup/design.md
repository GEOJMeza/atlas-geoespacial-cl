# Design: add-wetland-popup

## Context

El visor ya muestra los humedales con simbología por `proceso_humedal_urbano` y una leyenda flotante, pero no ofrece información al seleccionar una geometría. Se aprobaron cinco atributos para análisis territorial: `nombre_humedal`, `comuna`, `region`, `ha` y `proceso_humedal_urbano`. Ver `proposal.md` para la motivación.

## Goals / Non-Goals

- Goals: consultar esos cinco atributos con un clic, con jerarquía clara y estética coherente.
- Non-Goals: popup para otras capas, edición de datos, filtros nuevos, mostrar resolución/URLs/identificadores, añadir dependencias.

## Decisions

- **Contenido:** una sola plantilla con título (`nombre_humedal`), línea de ubicación (`comuna` · `region`), métrica (`ha`) y etiqueta de categoría (`proceso_humedal_urbano`). Se construye explícitamente con esos cinco campos; no se itera sobre todas las propiedades, para impedir que aparezcan campos técnicos.
- **Formato de superficie:** `Intl.NumberFormat("es-CL", { maximumFractionDigits: 2 })` más el sufijo `ha`. Ejemplo: `21,91 ha`.
- **Componente:** un `maplibregl.Popup` reutilizable, con botón de cierre, `maxWidth` acotado y anclaje automático. `closeOnClick` se desactiva y el cierre se gestiona explícitamente: se remueve el popup previo antes de abrir otro y se cierra al hacer clic en zona sin humedales. Así un segundo clic reemplaza el popup en lugar de cerrarlo.
- **Estilo:** se reutilizan las clases Tailwind ya presentes en el panel (`bg-white/95`, `rounded-xl`, `shadow-lg`, `ring-1 ring-slate-200`, textos `text-slate-*`). No se crea CSS nuevo ni se importan librerías adicionales.
- **Eventos:** se registra un único manejador `click` en el mapa y se usa `queryRenderedFeatures` sobre las subcapas `fill`, `line` y `circle` presentes. Así no hay manejadores por capa que deban revincularse cuando el estilo cambia por fallback, y las capas ocultas no responden.

## Risks / Trade-offs

- [Remontaje del estilo deja manejadores obsoletos] → un único manejador en el mapa consulta las capas existentes en cada clic → se verifica tras forzar el fallback.
- [Popup cerca del borde del viewport] → `maxWidth` acotado y anclaje automático → se verifica al redimensionar.
- [Formato numérico distinto según el navegador] → se usa `Intl.NumberFormat` con locale explícito → se verifica con un valor decimal del dataset.

## Criterios de aceptación

- [ ] Un clic sobre un humedal abre el popup con exactamente los cinco atributos aprobados, en el orden título → ubicación → métrica → categoría.
- [ ] `ha` se muestra en formato `es-CL`, con hasta dos decimales y sufijo `ha`.
- [ ] No aparecen `objectid`, `cod_humedal`, `srid`, `resolucion`, `url_res_bcn` ni `url_simbio`.
- [ ] El popup usa el lenguaje visual del panel flotante y no añade dependencias.
- [ ] El panel de capas y la leyenda conservan su posición, colapso y visibilidad; no hay barras de desplazamiento.
- [ ] Un segundo clic reemplaza el popup y un clic en zona vacía lo cierra.
- [ ] Tras un cambio de estilo por fallback, el popup sigue funcionando sin manejadores duplicados.
- [ ] No hay errores en consola al seleccionar humedales.

## Migration Plan

Sin migración de datos. Rollback: retirar la plantilla del popup y los manejadores de clic, dejando el visor como estaba. Puede archivarse de forma independiente de `simbologia-tipo-proceso`.

## Open Questions

_Ninguna._
