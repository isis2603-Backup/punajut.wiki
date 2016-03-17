**API REST DISEÑADA POR Juan Pablo Gonzalez**

Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/viajeros|Lista los usuario(READ)|||Colección de usuarios del Sistema|
 **GET** |/viajeros/:nickname/:password|Obtiene los atributos de un usuario, es decir, un usuario dado su nickname y su password (READ)|@PathParam nickname: Identificador del viajero@PathParam password: Segundo identificador del viajero||Atributos del evento| 
 **POST** |/viajeros|Agrega un viajero a la lista||Objeto JSON de Respuesta a crear|Instancia de viajero agregada| 
 **PUT** |/viajeros/:id|Actualiza un viajero|@PathParam id: Identificador del usuario|Objeto JSON de Respuesta a crear|Se actualiza el viajero| 
 **DELETE** |/viajeros/:nickname/:password|Borra un viajero del listado(DELETE)|@PathParam nickname: Identificador del usuario@PathParam password: Segundo identificador del viajero|||

JSON

ESTRUCTURA JSON:
<pre>
[
  {
    "nickname" : '',    /* string*/
    "password" : '',  /* String */
    "extraInfo" : '',  /* String */
    "email" : '',  /* String */
    "name" : '',  /* String */
    "lastName" : ''  /* String */
  } /* Otros usuarios públicos */
]
</pre>