Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/eventoVisual|Lista los eventos del usuario (READ)|||Colección de eventos del Usuario|
 **GET** |/eventoVisual/:id|Obtiene los atributos de un evento, es decir, un evento  dado su ID (READ)|@PathParam id: Identificador del evento||Atributos del evento| 
 **POST** |/eventoVisual|Agrega un evento a la lista de los eventos del usuario|||Instancia de evento agregada| 
 **PUT** |/eventoVisual/:id|Actualiza un evento|@PathParam id: Identificador del evento||Se actualiza el evento| 
 **DELETE** |/eventoVisual/:id|Borra un evento del listado de itinerarios del usuario(DELETE)|@PathParam id: Identificador del evento|||
