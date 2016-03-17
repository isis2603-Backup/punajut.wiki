**API REST DISEÑADA POR Ricardo Angel**

| Metodo 	| URI                         	| Acción                                                                                      	| Parametros                                                                                                                                                           	| Cuerpo                             	| Retorno                                                                         	|
|--------	|-----------------------------	|---------------------------------------------------------------------------------------------	|----------------------------------------------------------------------------------------------------------------------------------------------------------------------	|------------------------------------	|---------------------------------------------------------------------------------	|
| **GET**    	| viajeros/idViajero/foro                       	|                          Obtiene todos  los objetos  JSON de Foro.                          	|                                                                                                                                                                      	|                                    	| Colección de objetos JSON   Foro y el total  de registros  en la base de datos. 	|
| **GET**    	| viajeros/idViajero/foro/:idCat                	|         Obtener los atributos de  una instancia de Foro  en formato  JSON(RETRIEVE)         	|                                                       **@PathParam idCat:**  Identificador del  registro Categoria                                                       	|                                    	|              Objeto JSON con detalle  de la instancia de Categoria              	|
| **GET**    	| viajero/foro/:idCat/:idDis         	|       Obtener los atributos de  una instancia de Discusion  en formato  JSON(RETRIEVE)      	|                           **@PathParam idCat:**  Identificador del  registro Categoria **@PathParam idDis**: Identificador del  registro Discusion                           	|                                    	| Objeto JSON con detalle  de la instancia de Discusion                           	|
| **GET**    	| viajero/foro/:idCat/:idDis /:idRes 	|       Obtener los atributos de  una instancia de Respuesta  en formato  JSON(RETRIEVE)      	| **@PathParam idCat:** Identificador del registro Categoria **@PathParam idDis:** Identificador del registro Discusion **@PathParam idRes:** identificador del registro Respuesta 	|                                    	|              Objeto JSON con detalle  de la instancia de Respuesta              	|
| **POST**   	| viajero/foro/:idCat/               	|                      Crear una nueva  instancia de  Discusion (CREATE)                      	|                                                        **@PathParam idCat:** identificador del registro Categoria                                                        	| Objeto JSON  de Discusion  a crear 	|                         Objeto JSON de  Discusion creado                        	|
| **POST**   	| viajero/foro/:idCat/:idDis         	|                      Crear una nueva  instancia de  Respuesta (CREATE)                      	|                            **@PathParam idCat:**  Identificador del registro Categoria **@PathParam idDis:** Identificador del registro Discusion                            	|  Objeto JSON de Respuesta a crear  	|                         Objeto JSON de  Respuesta creado                        	|
| **POST**   	| viajero/foro/:idCat/:idDis /:idRes 	| Crear una nueva instancia de Respuesta (CREATE) que responde a otra  instancia de Respuesta 	| **@PathParam idCat:** Identificador del registro Categoria **@PathParam idDis:** Identificador del registro Discusion **@PathParam idRes:** identificador del registro Respuesta 	|  Objeto JSON de Respuesta a crear  	|                         Objeto JSON de  Respuesta creado                        	|
| **PUT**    	| viajero/foro/:idCat/:idDis         	|                        Actualiza una  instancia de Discusion (UPDATE)                       	|                            **@PathParam idCat:**  Identificador del registro Categoria **@PathParam** idDis: Identificador del registro Discusion                            	|      Objeto JSON  de Discusion     	|                      Objeto JSON de  Discusion actualizado                      	|
| **PUT**    	| viajero/foro/:idCat/:idDis /:idRes 	|                        Actualiza una instancia de Respuesta (UPDATE)                        	| **@PathParam idCat:** Identificador del registro Categoria **@PathParam idDis:** Identificador del registro Discusion **@PathParam idRes:** identificador del registro Respuesta 	| Objeto JSON de Respuesta           	|                       Objeto JSON de Respuesta actualizado                      	|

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