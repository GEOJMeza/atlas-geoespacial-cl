# Tasks

## 1. Inventario y propuesta

- [x] 1.1 Identificar que el único archivo de código a modificar es `index.html` (bloque `<style>` y clases del HTML estático).
- [x] 1.2 Confirmar que se preservan todos los `id`, el bloque `<script>` completo, la lógica MapLibre, los datos y las specs funcionales.

## 2. Aplicación del estilo Claymorphism

- [x] 2.1 Reemplazar el bloque `<style>` en `index.html` con tokens Claymorphism, tipografía amigable y robusta, fondo `#eef2ff`, receta de sombras clay y pasteles independientes.
- [x] 2.2 Actualizar las clases del HTML estático (`body`, `#layer-panel`, cabecera, `#basemap-status`, `#toggle-panel-btn`, `#process-legend` y título) manteniendo todos los `id` y atributos `aria-*`.
- [x] 2.3 Estilizar mediante CSS los nodos generados por JS (`#layer-list > label`, checkbox, `Cargando...`/`Error`, popup, badge y botón de cierre) y controles nativos de MapLibre con contraste ≥ 4.5:1 y hover/pressed profundos.

## 3. Verificación funcional y visual

- [x] 3.1 Confirmar que el bloque `<script>` y todos los `id` permanecen intactos.
- [ ] 3.2 Abrir `index.html` en el navegador para comprobar carga de capa, toggle de panel, leyenda, popup y estética Claymorphism.
