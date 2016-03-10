**API REST DISEÑADA POR Juan Pablo Gonzalez**

Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/Usuario:id|obtiene un usuario cuando inicia sesion|@PathParam id: Identificador del usuario||Atributos del usuarios aparte de los que son privados|
 **POST** |/Usuario|Crea un usuario nuevo|entra toda la informacion necesaria para la creacion del usuario||instancia de usuario agregado y inicia sesion retornando los datos publicos| 
 **PUT** |/Usuario:id|actualiza un usuario|@PathParam id: Identificador del usuario||Se actualiza el evento| 
 **DELETE** |/Usuario:id|elimina la cuenta|@PathParam id: Identificador del usuario|||

