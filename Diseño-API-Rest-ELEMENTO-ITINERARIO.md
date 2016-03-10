**API REST DISEÑADA POR Maria Arevalo**

Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/itinerario|Lista de los itinerarios(READ)|||Colección de itinerarios del usuario|
 **GET** |/itinerario/:id|Obtiene el itinerario dado un id(READ)|@PathParam id: Identificador del itinerario||Objeto de tipo itinerario| 
 **POST** |/itinerario|Agrega un itinerario a la lista de itinerarios del usuario|||Itinerario agregado| 
 **PUT** |/itinerario/:id|Actualiza un itinerario|@PathParam id:Identificador del evento||Se actualiza el itinerario| 
 **DELETE** |/itinerario/:id|Borra un itinerario del llisado de itinerarios del usuario(DELETE)|@PathParam id: Identificador del itinerario|||
