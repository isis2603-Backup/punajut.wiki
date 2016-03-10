Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/eventoManejo|Lista los eventos del usuario (READ)|||Colección de eventos del Sistema|
 **GET** |/eventoManejo/:id|Obtiene los atributos de un evento, es decir, un evento  dado su ID (READ)|@PathParam id: Identificador del evento||Atributos del evento| 
 **POST** |/eventoManejo|Agrega un evento a la lista de los eventos del Sistema|||Instancia de evento agregada| 
 **PUT** |/eventoManejo/:id|Actualiza un evento|@PathParam id: Identificador del evento||Se actualiza el evento| 
 **DELETE** |/eventoManejo/:id|Borra un evento del listado de itinerarios del Sistema(DELETE)|@PathParam id: Identificador del evento|||

JSON

ESTRUCTURA JSON:
<pre>
{ "id" : 1, /* Long */ "nombre" : '' /* String */ }
</pre>