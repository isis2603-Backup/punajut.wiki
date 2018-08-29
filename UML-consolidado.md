![UML Consolidado](https://api.genmymodel.com/projects/_eCMqoL-OEeWkXZVdRuuz2A/diagrams/_eCNRs7-OEeWkXZVdRuuz2A/jpeg)

Las entidades que identificamos son: 
* **Viajero:** Un viajero tiene un login y un password. Otros datos del viajero son su email, edad, nombre y teléfono. Viajero tiene una relación con la clase Itinerario (un viajero puede tener varios itinerarios) y otra relación con la clase Recuerdo (el viajero puede crear recuerdos de sus viajes).
* **Itinerario:** Un viajero puede tener uno o muchos itinerarios.
* **VisitaCiudad:** VisitaCiudad tiene una ciudad y también los eventos del viajero.
* **Ciudad:** Una ciudad tiene un nombre, latitud y longitud, una descripción y muchos eventos.
* **EventoViajero:** Un viajero puede elegir eventos a los que quiere asistir.
* **Evento:** Un evento tiene una descripción, fecha de su inicio, fecha de su fin y precio entre otros.
