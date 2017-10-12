## Introducción

Esta aplicación provee a los usuarios de una "tienda virtual" en la que se puede añadir un carrito de compra virtual y distintos productos, así como eliminarlos.

### Entidades

El diagrama de clases utilizado para este paquete es el que se proporcionó como retroalimentación en el trabajo ECP1:

![Class diagram for Strategy Pattern](https://github.com/MiguelArber/APAW-ECP2-MiguelArber/blob/master/docs/ECP-shoppingCart-article.png)

## API Rest

Las siglas **REST** o *REpresentational State Transfer*, es un tipo de arquitectura de desarrollo web que se apoya en el estándar **HTTP**. **REST** permite crear servicios y aplicaciones que pueden ser usadas por cualquier dispositivo o cliente que entienda **HTTP**.

### Crear un nuevo carrito de la compra

> Admite varias veces el mismo carrito, pero no llamadas sin nombre de carrito o con nombre de carrito vacío.

Ejemplo: `POST /shoppingCart {Carrito}`

|Entrada|Respuesta|Error|
|-------|---------|-----|
|Nombre del carrito  `ShoppingCart name: String`|`CREATED (201)`|`BAD_REQUEST (400)  {"error":"ShoppingCartFieldInvalidException"}`|

### Crear un nuevo articulo

> Admite varias veces el mismo artículo, pero no llamadas sin nombre de artículo o con nombre de artículo vacío.

Ejemplo: `POST /article {Articulo}`

|Entrada|Respuesta|Error|
|-------|---------|-----|
|Nombre del artículo  `Article name: String`|`CREATED (201)`|`BAD_REQUEST (400)  {"error":"ArticleFieldInvalidException"}`|

### Obtener un carrito existente

> Devuelve el nombre y el ID de un carrito ya existente. En caso de no exisitir el ID devolverá un error.

Ejemplo: `GET /shoppingCart/1`

|Parámetros|Respuesta|Error|
|-------|---------|-----|
| -- |`OK (200)`|`BAD_REQUEST (400) {"error":"ShoppingCartIdNotFoundException"} {"error":"RequestInvalidException"}`|

### Obtener un articulo existente

> Devuelve el nombre y el ID de un artículo ya existente. En caso de no exisitir el ID devolverá un error.

Ejemplo: `GET /article/1`

|Parámetros|Respuesta|Error|
|-------|---------|-----|
| -- |`OK (200)`|`BAD_REQUEST (400) {"error":"ArticleIdNotFoundException"} {"error":"RequestInvalidException"}`|

### Borrar un carrito

> Elimina un carrito de la compra. Devuelve OK si lo consigue, devuelve BAD_REQUEST en caso contrario.

Ejemplo: `DELETE /shoppingCart/1`

|Parámetros|Respuesta|Error|
|-------|---------|--------|
| -- |`OK (200)`|`BAD_REQUEST (400) {"error":"RequestInvalidException"}`


### Borrar un articulo

> Elimina un artículo. Devuelve OK si lo consigue, devuelve BAD_REQUEST en caso contrario.

Ejemplo: `DELETE /article/1`

|Parámetros|Respuesta|Error|
|-------|---------|--------|
| -- |`OK (200)`|`BAD_REQUEST (400) {"error":"RequestInvalidException"}`|

## Posibles futuras mejoras:

> ### Añadir un articulo a un carrito de la compra

> Añade el artículo ecogido al carrito de la compra elegido.

> Ejemplo: `POST /article {1:2}`

> |Entrada|Respuesta|Error|
> |-------|---------|-----|
> |Id del carrito  `ShoppingCart id: int`  Id del artículo: `Article id: int`|`CREATED (201)`|`BAD_REQUEST (400)  {"error":"ShoppingCartIdNotFoundException"} {"error":"ArticleIdNotFoundException"}`|

> ### Listado de articulos en un carrito de la compra

> Devuelve el listado de los id de los artículos en un carrito con el id indicado.

> Ejemplo: `GET /shoppingCart/2/articles`

> |Parámetros|Respuesta|Error|
> |-------|---------|-----|
> | -- |`OK (200) {{"id":2,"name":"Carrito"},["id":3, "id":5, "id":7]}}`|`BAD_REQUEST (400) {"error":"ShoppingCartIdNotFoundException"} {"error":"RequestInvalidException"}`|


> ##### Anotaciones:
> En la primera issue el TDD realizado no fue del todo correcto.