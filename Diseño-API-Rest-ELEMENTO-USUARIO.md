**API REST DISEÑADA POR Juan Pablo Gonzalez**

| Metodo 	| URI                         	| Acción                                                                                      	| Parametros                                                                                                                                                           	| Cuerpo                             	| Retorno                                                                         	|
|--------	|-----------------------------	|---------------------------------------------------------------------------------------------	|----------------------------------------------------------------------------------------------------------------------------------------------------------------------	|------------------------------------	|---------------------------------------------------------------------------------	|
| **GET**    	| /usuario|                          Obtiene todos  los objetos  JSON de usuario.                          	|                                                                                                                                                                      	|                                    	| Colección de objetos JSON   usuario y el total  de registros  en la base de datos. 	|
| **GET**    	| /usuario/:nickname/:password                	|         Obtener los atributos de  una instancia de usuario en formato  JSON(RETRIEVE)         	|                                                       **@PathParam idCat:**  Identificador del  registro usuario |                                    	|              Objeto JSON con detalle  de la instancia de usuario|

| **POST**   	| /usuario/:nickname/               	|                      Crear una nueva  instancia de  usuario (CREATE)                      	|                                                        **@PathParam idCat:** identificador del registro usuario | Objeto JSON  de Discusion  a crear 	|                         Objeto JSON de  Discusion creado                        	|

| **PUT**    	| /usuario/:password         	|                        Actualiza una  instancia de usuario(UPDATE)                       	|                            **@PathParam nickname:**  Identificador del usuario**@PathParam** password: Identificador del usuario |      Objeto JSON  de Discusion     	|                      Objeto JSON de  Discusion actualizado                      	|


**ESTRUCTURA JSON DEL RECURSO FORO**
<pre>
{
    "id": 99,
    "categorias": [
        {
            "id": 100,
            "discusiones": [
                {
                    "id": 101,
                    "titulo": "",
                    "inicial": {},
                    "respuestas": [
                        {
                            "id": 102,
                            "usuario": {
                                "id": 103,
                                "username": "",
                                "posts": 0,
                                "replies": 0,
                                "joinDate": "10/3/2016 11:32:44"
                            },
                            "contenido": "",
                            "enrespuesta": {},
                            "fecha": "10/3/2016 11:32:44"
                        }
                    ],
                    "visitas": 0,
                    "estado": "",
                    "usuarioOP": {
                        "id": 103,
                        "username": "",
                        "posts": 0,
                        "replies": 0,
                        "joinDate": "10/3/2016 11:32:44"
                    }
                }
            ]
        }
    ]
}
</pre>