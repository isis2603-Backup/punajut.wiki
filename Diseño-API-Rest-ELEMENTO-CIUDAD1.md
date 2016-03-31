**API REST DISEÑADA POR Sofia Hernandez**

Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/viajeros/:idViajero/itinerarios/:idItinerario/visitaCiudad/:idVisitaCiudad/ciudad|Devuelve una ciudad dado su id|@PathParam id: Identificador de la ciudad||Una ciudad |
 **POST** |/viajeros/:idViajero/itinerarios/:idItinerario/visitaCiudad/:idVisitaCiudad|Agrega una ciudad a visita ciudad|@PathParam ciudad||Instancia de ciudad agregada| 
 **PUT** |/viajeros/:idViajero/itinerarios/:idItinerario/visitaCiudad/:idVisitaCiudad/ciudad|Actualiza la ciudad cuyo id entra por parámetro en visita ciudad|@PathParam id: Identificador de la ciudad||Se actualiza la ciudad| 
 **DELETE** |/viajeros/:idViajero/itinerarios/:idItinerario/visitaCiudad/:idVisitaCiudad/ciudad|Borra la ciudad cuyo id entra por parametro de visita ciudad|@PathParam id: Identificador la ciudad|||
