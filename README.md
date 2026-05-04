# Examen Flutter DAM2

## Home

Se ha creado una pantalla `HomePage` sencilla.
Usa `Column` y `Row` para ordenar los elementos.
Tambien usa textos con estilos, una imagen con `Image.network`, una caja con texto y un boton.

## Rutas y navegacion

Las rutas estan en `routes.dart`.
La app empieza en `/home`.
El boton de la home navega a `/list` usando `Navigator.pushNamed`.

Antes no funcionaba bien porque `main.dart` no tenia configuradas las rutas.
Tambien faltaba la ruta `/list` dentro de `routes.dart`.
En `list_page.dart` se llamaba a `Home()`, pero esa clase no existia, por eso se cambio por `HomePage()`.
