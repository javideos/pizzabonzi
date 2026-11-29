# Pedidos Bonzi

Microapp de pedidos online de Pizza Bonzi. El cliente arma su pedido y lo envía por WhatsApp con el resumen listo.

No necesita instalación ni servidor: son archivos estáticos que se publican con GitHub Pages.

## Archivos

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | La página que ven los clientes. Lee la carta desde `productos.json`. |
| `productos.json` | La carta: categorías, productos, precios, fotos y si cada producto está visible. |
| `admin.html` | Panel para editar la carta sin tocar código. |
| `img/` | Logo y fotos de los productos. |

## Cómo cambiar la carta

Hay dos formas. Las dos terminan en un commit del archivo `productos.json`.

### 1. Con el panel (`admin.html`)

Abrí `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/admin.html`.

1. Pegá el repositorio (`usuario/nombre`), la rama (`main`) y tu token de GitHub, y tocá **Conectar**.
2. Podés ocultar o mostrar productos con el interruptor, buscar, reordenar con las flechas, **Editar** (nombre, categoría, descripción, precios, foto, sabores) y **Agregar producto**.
3. Tocá **Guardar en GitHub**. El panel hace el commit por vos (y sube las fotos nuevas a `img/`). La página se actualiza en 1 o 2 minutos.

Si no querés conectar el token, abrí tu `productos.json` con **Abrir productos.json sin conexión**, hacé los cambios, tocá **Descargar archivo** y subí el resultado al repositorio con git.

**Token de GitHub.** En GitHub: foto de perfil, Settings, Developer settings, Personal access tokens, Fine-grained tokens, Generate new token. En *Repository access* elegí solo el repositorio de la carta. En *Permissions*, *Contents*: **Read and write**. El token se guarda únicamente en el navegador donde lo pegues. Usá el panel solo desde tus dispositivos.

### 2. Editando el archivo a mano

Editá `productos.json` y hacé commit. Cada producto tiene esta forma:

```json
{
  "id": "p001",
  "cat": "Pizzas tradicionales",
  "nombre": "Muzzarella",
  "desc": "Salsa de tomate, muzzarella, orégano y aceitunas verdes",
  "precio": 24500,
  "precioChica": 20000,
  "visible": true,
  "foto": "img/pizza-muzzarella.jpg",
  "masa": true
}
```

- `visible: false` oculta el producto de la carta.
- `precioChica` es opcional. Si está, el cliente elige entre grande y chica. `precio` es el precio grande o el precio unitario.
- `masa: true` hace que el cliente elija al molde o a la piedra.
- `foto` es la ruta de la imagen. Vacío muestra un ícono.
- `sabores` es opcional: lista de `{ "n": "Humita", "foto": "img/empanada-humita.jpg" }`. Con `"docena": true` el cliente tiene que elegir exactamente 12.
- Las categorías aparecen en el orden en que figuran en el archivo.

## Fotos

Usá JPG de unos 500 píxeles de ancho para que carguen rápido en el celular. Subilas a `img/` y poné la ruta en `foto`. Desde el panel alcanza con **Elegir foto**: la achica y la sube sola.

## Otros datos del local

Horarios, dirección, número de WhatsApp y formas de pago están en `index.html`: el bloque `CONFIG` dentro de la etiqueta `<script>` y el encabezado.

## Publicarlo con GitHub Pages

1. En el repositorio, entrá a **Settings > Pages**.
2. En **Source**, elegí **Deploy from a branch**.
3. Elegí la rama `main` y la carpeta `/ (root)`, y guardá.
4. Queda disponible en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

Para probarlo en tu computadora no abras `index.html` con doble clic: el navegador no deja leer `productos.json` desde un archivo. Usá un servidor local, por ejemplo `python3 -m http.server` dentro de la carpeta.
