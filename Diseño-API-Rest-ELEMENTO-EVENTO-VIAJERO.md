**API REST DISEÑADA POR Sofia Hernandez**

Método                | URI | Acción | Parámetros| Cuerpo| Retorno|
:---------------------:|:--------:|:-------:|:------:|:------:|:------:|
 **GET** |/viajeros/:idViajero/itinerarios/:idItinerario/visitaCiudad/:idVisita/eventosViajero|Lista los eventos que el viajero visitará en una ciudad dada|||Lista de los eventos |
 **GET** |/viajeros/:idViajero/itinerarios/:idItinerario/visitaCiudad/:idVisita/eventosViajero/:idEventoViajero|Devuelve un evento dado su id de la lista de los eventos que visitará un viajero|||Un evento |
 **POST** |/viajeros/:idViajero/itinerarios/:idItinerario/visitaCiudad/:idVisita/eventosViajero|Agrega un evento a los seleccionados por el viajero|@PathParam evento||Instancia de evento agregada| 
 **PUT** |/viajeros/:idViajero/itinerarios/:idItinerario/visitaCiudad/:idVisita/eventosViajero:idEventoViajero|Actualiza el evento cuyo id entra por parámetro en la lista de los eventos que visitará el viajero|@PathParam id: Identificador del evento||Se actualiza el evento| 
 **DELETE** |/viajeros/:idViajero/itinerarios/:idItinerario/visitaCiudad/:idVisita/eventosViajero:idEventoViajero|Borra el evento cuyo id entra por parametro de la lista  de eventos que visitará el viajero|@PathParam id: Identificador del evento|||
