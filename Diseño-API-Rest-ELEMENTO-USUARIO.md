Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/Usuario:id|obtiene un usuario cuando inicia secion|@PathParam id: Identificador del usuario|||
 **POST** |/Usuario|Crea un usuario nuevo|||| 
 **PUT** |/Usuario:id|actualiza un usuario|||| 
 **DELETE** |/Usuario:id|elimina la cuenta||||


Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/eventoManejo|Lista los eventos del usuario (READ)|||Colección de eventos del Usuario|
 **GET** |/eventoManejo/:id|Obtiene los atributos de un evento, es decir, un evento  dado su ID (READ)|@PathParam id: Identificador del evento||Atributos del evento| 
 **POST** |/eventoManejo|Agrega un evento a la lista de los eventos del usuario|||Instancia de evento agregada| 
 **PUT** |/eventoManejo/:id|Actualiza un evento|@PathParam id: Identificador del evento||Se actualiza el evento| 
 **DELETE** |/eventoManejo/:id|Borra un evento del listado de itinerarios del usuario(DELETE)|@PathParam id: Identificador del evento|||
