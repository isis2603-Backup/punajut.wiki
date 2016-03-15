**API REST DISEÑADA POR Juan Pablo Gonzalez**

Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/usuario|Lista los usuario(READ)|||Colección de usuarios del Sistema|
 **GET** |/usuario/:nickname/:password|Obtiene los atributos de un usuario, es decir, un usuario dado su nickname y su password (READ)|@PathParam nickname: Identificador del usuario@PathParam password: Segundo identificador del usuario||Atributos del evento| 
 **POST** |/usuario|Agrega un usuario a la lista||Objeto JSON de Respuesta a crear|Instancia de usuario agregada| 
 **PUT** |/usuario/:id|Actualiza un usuario|@PathParam id: Identificador del usuario|Objeto JSON de Respuesta a crear|Se actualiza el usuario| 
 **DELETE** |/usuario/:nickname/:password|Borra un usuario del listado(DELETE)|@PathParam nickname: Identificador del usuario@PathParam password: Segundo identificador del usuario|||

JSON

ESTRUCTURA JSON:
<pre>
[
  {
    "nickname" : '',    /* string*/
    "password" : ''  /* String */
    "extraInfo" : ''  /* String */
    "email" : ''  /* String */
    "name" : ''  /* String */
    "lastName" : ''  /* String */
  }, /* Otros itinerarios públicos */
]
</pre>