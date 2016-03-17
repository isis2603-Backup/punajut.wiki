**API REST DISEÑADA POR Julio Poveda**

Definimos el recurso Comunidad para que un viajero no sólo vea sus itinerarios, sino que también pueda ver los itinerarios de otros viajeros para opinar sobre éstos y crear un itinerario con base en uno de ellos.

Algunos requests de éste recurso son:

* Obtener la lista de los itinerarios (GET)
* Obtener los atributos de un itinerario dado su id (GET)
* Agregar un nuevo itinerario a la comunidad (POST)
* Eliminar un itinerario de la comunidad (DELETE)

Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/comunidades|Lista los registros de Comunidad, es decir, los itinerarios públicos de las personas (READ)|||Colección de registros de Comunidad|
 **GET** |/comunidades/:id|Obtiene los atributos de una instancia de Comunidad, es decir, un itinerario público dado su ID (READ)|**@PathParam id**: Identificador del registro||Atributos de la instancia de Comunidad| 
 **POST** |/comunidad|Comparte una instancia de la entidad Comunidad, es decir, un itinerario se vuelve público||ID de la instancia de Comunidad a compartir|Instancia de Comunidad compartida|
 **POST** |/comunidad|Se publica un comentario sobre una instancia de la entidad Comentario|**@PathParam id**:ID de la instancia de Comunidad que se va a comentar. **@PathParam comentario**:Comentario de una instancia de Comunidad||Instancia de Comunidad comentada| 
 **PUT** |/comunidad/:comentario|Actualiza un comentario en una instancia de Comentario (UPDATE)|**@PathParam id**: Identificador del registro||Se actualiza un comentario en una instancia de Comentario|
 **DELETE** |/comunidad/:id|Borra un itinerario del listado de itinerarios públicos (DELETE)|**@PathParam id**: Identificador del registro|| 
 **DELETE** |/comunidad/:comentario|Borra comentario asociado a un itinerario (DELETE)|**@PathParam id**: Identificador del registro||

**JSON**

Si se le solicita al servidor una lista de los itinerarios públicos, el servidor retorna un arreglo de la siguiente manera:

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

**DIAGRAMA DE SECUENCIA**

Éste diagrama de secuencia corresponde al request que pide los itinerarios establecidos como públicos (no retorna todos al mismo tiempo, únicamente retorna los 5 primeros para visualizarlos).

![Diagrama de secuencia recurso Comunidad](https://api.genmymodel.com/projects/_jg1ZUOxLEeW6A_AbwsZiiQ/diagrams/_jg2AZOxLEeW6A_AbwsZiiQ/jpeg)
