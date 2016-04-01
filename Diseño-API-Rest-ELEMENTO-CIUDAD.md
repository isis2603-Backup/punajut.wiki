**API REST DISEÑADA POR Julio Poveda**

Los requests de éste recurso son:

* Obtener la lista de las ciudades registradas en el sistema (GET)
* Obtener la información básica de una ciudad dada su id (GET)
* Agregar una nueva ciudad al sistema (POST)
* Actualiza la información de una ciudad dada su id (PUT)
* Eliminar una ciudad del sistema (DELETE)

Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/ciudades|Lista los registros de Ciudad (READ)|**@QueryParam page**: página a consultar **@QueryParam maxRecords**: _Si se omite alguno de los parámetros, se obtiene todos los registros de la base de datos_||Colección de registros de Cuidad|
 **GET** |/ciudades/:ciudadesid|Obtener los atributos de una instancia de Ciudad (READ)|**@PathParam ciudadesid**: Identificador del registro||Atributos de la instancia de Ciudad| 
 **POST** |/ciudades|Crear una nueva instancia de la entidad Ciudad (CREATE) ||Atributos de la instancia de Ciudad a crear|Instancia de Ciudad creada, incluyendo su nuevo ID| 
 **PUT** |/ciudades/:ciudadesid|Actualiza una instancia de la entidad Ciudad (UPDATE)|**@PathParam ciudadesid**: Identificador del registro|Objeto JSON de Ciudad|Instancia de Ciudad actualizada|
 **DELETE** |/ciudades/:ciudadesid|Borra instancia de Ciudad en el servidor (DELETE)|**@PathParam ciudadesid**: Identificador del registro|| 

**JSON**

<pre>
[
  {
    "ciudadesid" : 1,    /* Long */
    "nombre" : Londres,    /* String*/
    "descripcion" : ''  /* String */
    "clima" : ''  /* String */
    "longitud" : ''  /* Long */
    "latitud" : ''  /* Long */
    "eventos" : []  /* Colección de registros de Evento */
    "imagenes" : []  /* Colección de imagenes de la ciudad */
  }, {
    "ciudadesid" : 2,    /* Long */
    "nombre" : Nueva York,    /* String*/
    "descripcion" : ''  /* String */
    "clima" : ''  /* String */
    "longitud" : ''  /* Long */
    "latitud" : ''  /* Long */
    "eventos" : []  /* Colección de registros de Evento */
    "imagenes" : []  /* Colección de imagenes de la ciudad */
  } /* Otras ciudades*/
]
</pre>