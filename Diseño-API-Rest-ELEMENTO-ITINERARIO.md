**API REST DISEÑADA POR Maria Arevalo**

Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/viajeros/id/itinerarios|Lista de los itinerarios(READ)|||Colección de itinerarios del usuario|
 **GET** |/viajeros/id/itinerarios/:id|Obtiene el itinerario dado un id(READ)|@PathParam id: Identificador del itinerario||Objeto de tipo itinerario| 
 **POST** |/viajeros/id/itinerarios|Agrega un itinerario a la lista de itinerarios del usuario|||Itinerario agregado| 
 **PUT** |/viajeros/id/itinerarios/:id|Actualiza un itinerario|@PathParam id:Identificador del evento||Se actualiza el itinerario| 
 **DELETE** |/viajeros/id/itinerarios/:id|Borra un itinerario del llisado de itinerarios del usuario(DELETE)|@PathParam id: Identificador del itinerario|||

Estructura JSON
`{ "id": /*Long*/, 
   "name": /*String*/, 
   "fechaInicio": /*Date*/,
   "fechaFin": /*Date*/
 }`