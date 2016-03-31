**API REST DISEÑADA POR Rafael Cardenas**

Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/viajeros/:idViajero/itinerarios/:idItinerario/visitaCiudad/:idVisitaCiudad/ciudad/eventos|Lista los eventos de la ciudad(READ)|||Colección de eventos de la ciudad|
 **POST** |/viajeros/:idViajero/itinerarios/:idItinerario/visitaCiudad/:idVisitaCiudad/ciudad/:evento|Agrega un evento a la lista de los eventos de la ciudad||Objeto JSON de Respuesta a crear|Instancia de evento agregada| 
 **PUT** |/viajeros/:idViajero/itinerarios/:idItinerario/visitaCiudad/:idVisitaCiudad/ciudad/:evento|Actualiza el evento cuyo id entra por parametro en la lista de los eventos de la ciudad|@PathParam id: Identificador del evento||Se actualiza el evento| 
 **DELETE** |/viajeros/:idViajero/itinerarios/:idItinerario/visitaCiudad/:idVisitaCiudad/ciudad/:evento|Borra el evento cuyo id entra por parametro de la lista de eventos  de la ciudad(DELETE)|@PathParam id: Identificador del evento|||

JSON

ESTRUCTURA JSON:
<pre>
[
  { 
    "id" : 1,             /* Long */
    "tipo" : '',          /* String*/ 
    "calificación" : '' , /* double*/
    "precio" : '',        /* double */
    "descripción" '',     /* String*/ 
    "opiniones" : '',     /* String[]*/ 
    "lugar" : '',         /* String*/ 
    "horario" : '',       /* Date*/ 
  }
]
</pre>