**API REST DISEÑADA POR Julio Poveda**

Algunos requests de éste recurso son:

* Obtener la lista de las ciudades registradas en el sistema (GET)
* Obtener la información básica de una ciudad dada su id (GET)
* Agregar una nueva ciudad al sistema (POST)
* Eliminar una ciudad del sistema (DELETE)

Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/ciudades|Lista los registros de Ciudad (READ)|**@QueryParam page**: página a consultar **@QueryParam maxRecords**: _Si se omite alguno de los parámetros, se obtiene todos los registros de la base de datos_||Colección de registros de Cuidad|
 **GET** |/comunidades/:ciudadesid|Obtener los atributos de una instancia de Ciudad (READ)|**@PathParam ciudadesid**: Identificador del registro||Atributos de la instancia de Ciudad| 
 **POST** |/ciudades|Crear una nueva instancia de la entidad Ciudad (CREATE) ||Atributos de la instancia de Ciudad a crear|Instancia de Ciudad creada, incluyendo su nuevo ID|
 **POST** |/comunidad|Se publica un comentario sobre una instancia de la entidad Comentario|**@PathParam id**:ID de la instancia de Comunidad que se va a comentar. **@PathParam comentario**:Comentario de una instancia de Comunidad||Instancia de Comunidad comentada| 
 **PUT** |/comunidad/:comentario|Actualiza un comentario en una instancia de Comentario (UPDATE)|**@PathParam id**: Identificador del registro||Se actualiza un comentario en una instancia de Comentario|
 **DELETE** |/comunidad/:id|Borra un itinerario del listado de itinerarios públicos (DELETE)|**@PathParam id**: Identificador del registro|| 
 **DELETE** |/comunidad/:comentario|Borra comentario asociado a un itinerario (DELETE)|**@PathParam id**: Identificador del registro||

**JSON**

<pre>
[
  {
    "id" : 1,    /* Long */
    "viajero" : ''  /* String */
    "comentario" : ''  /* String */
  }, {
    "id" : 1,    /* Long */
    "viajero" : ''  /* String */
    "comentario" : ''  /* String */
  } /* Otros itinerarios públicos */
]
</pre>