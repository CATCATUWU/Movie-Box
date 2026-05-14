# Rutas públicas y dinámicas del proyecto

## Rutas públicas (frontend)

Estas son las rutas definidas en `client/src/App.js` que no usan un `PrivateRoute` para control de acceso.

- `/`
  - Página principal (`Home`)
- `/catalog`
  - Listado de productos/películas (`Catalog`)
- `/nuevo-producto`
  - Página para crear un nuevo producto (`NuevoProducto`)
- `/cart`
  - Página del carrito de compras (`CartPage`)
- `/profile`
  - Página de perfil de usuario (`ProfilePage`)
- `/auth`
  - Página de autenticación / login-register (`AuthPage`)

## Rutas dinámicas (frontend)

Estas rutas reciben parámetros URL dinámicos.

- `/producto/:id`
  - Página de detalle de producto/película (`ProductoPage`)
  - Parámetro: `id`
- `/detalle-compra/:id`
  - Página de detalle de una compra específica (`DetalleCompra`)
  - Parámetro: `id`

## Rutas con autenticación / protección

En `client/src/App.js`, las siguientes rutas usan `PrivateRoute`:

- `/detalle-compra/:id`
  - Requiere rol `Cliente` o `Comprador`
- `/mis-compras`
  - Requiere rol `Cliente` o `Comprador`
- `/reporte-ventas`
  - Requiere rol `vendedor` o `Vendedor`

## Notas

- `PageTransitionLayout` envuelve a `/catalog` y `/producto/:id` para animaciones de página.
- `PrivateRoute` redirige a `/auth` cuando el usuario no está autenticado.
