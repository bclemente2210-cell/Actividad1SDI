# UI Kit - Sistema de Gestión de Rescates

Este proyecto es una pequeña librería de componentes visuales (botones, formularios, tarjetas y etiquetas) hecha solo con HTML y CSS. La hice para tener un diseño ordenado que pueda reutilizar en las páginas del sistema de rescates.

Los colores principales son **crema** para el fondo y **morado oscuro** para los botones.

## Archivos
- `index.html`: página donde se muestran todos los componentes de ejemplo.
- `style.css`: archivo con todos los estilos.
- `README.md`: esta guía.

## Cómo usarlo
1. Copia el archivo `style.css` en tu proyecto.
2. En el `<head>` de tu página, agrega esta línea:
```html
<link rel="stylesheet" href="style.css">
```
3. Usa las clases que se explican abajo.

## Colores
Los colores están guardados en variables al inicio de `style.css`, así que si quiero cambiar uno, lo cambio en un solo lugar.

| Color | Para qué se usa |
|---|---|
| Crema | Fondo de la página |
| Morado oscuro | Botón principal y detalles |
| Beige | Botón secundario |
| Rojo | Errores y botón de peligro |
| Verde | Mensajes de éxito |
| Amarillo | Advertencias |

## Componentes

### Botones
```html
<button type="button" class="btn">Guardar</button>
<button type="button" class="btn btn-secondary">Cancelar</button>
<button type="button" class="btn btn-danger">Eliminar</button>
```
- `btn`: botón morado, para la acción principal.
- `btn-secondary`: botón beige, para acciones menos importantes.
- `btn-danger`: botón rojo, para acciones peligrosas como eliminar.

Todos cambian de color al pasar el mouse y se resaltan cuando se seleccionan con el teclado.

### Formularios
```html
<label class="form-label" for="nombre">Nombre</label>
<input class="form-control" type="text" id="nombre">

<select class="form-control">
  <option>Perros</option>
</select>
```
Los campos tienen borde y espacio interno. Cuando haces clic en uno, se le agrega una sombra morada.

### Tarjetas
```html
<article class="card">
  <h3>Max</h3>
  <p>Perro · 2 años</p>
</article>
```
Sirven para mostrar la información de un animal. Tienen sombra y bordes redondeados.

### Etiquetas (badges)
```html
<span class="badge badge-high">Alta</span>
<span class="badge badge-medium">Media</span>
<span class="badge badge-low">Baja</span>
```
Indican la urgencia de un caso: alta, media o baja.

### Alertas
```html
<div class="alert alert-success">Guardado correctamente.</div>
<div class="alert alert-error">Ocurrió un error.</div>
```
Hay tres tipos: `alert-success`, `alert-error` y `alert-warning`.

## Cosas que tuve en cuenta
- Los textos se leen bien sobre los colores de fondo.
- Se puede navegar con el teclado y se ve dónde está el foco.
- Las tarjetas se acomodan solas según el tamaño de la pantalla, así que también se ven bien en celular.

## Autor
Byron Ruben Clemente Borbor - Universidad Técnica de Manabí
