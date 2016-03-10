![UML Consolidado](https://api.genmymodel.com/projects/_eCMqoL-OEeWkXZVdRuuz2A/diagrams/_eCNRs7-OEeWkXZVdRuuz2A/jpeg)

Las entidades que identificamos son: 
* **Viajero:** Un viajero tiene un login y un password. Otros datos del viajero son su email, edad, nombre y teléfono. Viajero tiene una relación con la clase Itinerario (un viajero puede tener varios itinerarios) y otra relación con la clase Recuerdo (el viajero puede crear recuerdos de sus viajes).
* **Itinerario:** Un viajero puede tener uno o muchos itinerarios.
* **Comunidad:** Todos los viajeros pueden acceder a "Comunidad" si ellos lo desean. "Comunidad" es una colección de itinerarios configurados como "públicos". Los viajeros pueden ver en Comunidad los itinerarios de otros viajeros que los configuraron como públicos. Comunidad tiene un foro.
* **Foro:** Es el lugar donde la gente puede discutir sobre cualquier tema sobre viajes.