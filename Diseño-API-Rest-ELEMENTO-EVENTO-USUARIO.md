Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/usuario/:idUsuario/itinerario/:idItinerario/eventosCiudad/:idCiudad/eventosUsuario|Lista los eventos de una ciudad  seleccionado por el usuario (READ)|||Lista de los eventos |
 **POST** |/eventoVisual/:id/timeline|Agrega un evento a los seleccionados por el usuario|||Instancia de evento agregada| 
 **PUT** |/eventoVisual/:id/timeline|Actualiza el evento cuyo id entra por parametro en la lista de los eventos seleccionados por el usuario|@PathParam id: Identificador del evento||Se actualiza el evento| 
 **DELETE** |/eventoVisual/:id|Borra el evento cuyo id entra por parametro de la lista  de eventos seleccionados por el usuario(DELETE)|@PathParam id: Identificador del evento|||
