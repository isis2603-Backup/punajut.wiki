Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/Usuario:id|obtiene un usuario cuando inicia sesion|@PathParam id: Identificador del usuario||Atributos del usuarios aparte de los que son privados|
 **POST** |/Usuario|Crea un usuario nuevo|entra toda la informacion necesaria para la creacion del usuario||instancia de usuario agregado y inicia sesion retornando los datos publicos| 
 **PUT** |/Usuario:id|actualiza un usuario|@PathParam id: Identificador del usuario||Se actualiza el evento| 
 **DELETE** |/Usuario:id|elimina la cuenta|@PathParam id: Identificador del usuario|||


Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/eventoManejo|Lista los eventos del usuario (READ)|||Colección de eventos del Usuario|
 **GET** |/eventoManejo/:id|Obtiene los atributos de un evento, es decir, un evento  dado su ID (READ)|@PathParam id: Identificador del evento||Atributos del evento| 
 **POST** |/eventoManejo|Agrega un evento a la lista de los eventos del usuario|||Instancia de evento agregada| 
 **PUT** |/eventoManejo/:id|Actualiza un evento|@PathParam id: Identificador del evento||Se actualiza el evento| 
 **DELETE** |/eventoManejo/:id|Borra un evento del listado de itinerarios del usuario(DELETE)|@PathParam id: Identificador del evento|||
