#PUNAJUT
Grupo de trabajo de la clase de Desarrollo de Software en Equipo 2016-1.
## Miembros:
* Rafael Cardenas Gasca - código:201413747 (LIDER DE DISEÑO)
* Ricardo Andrés Ángel Villadiego - código: 201423057 (LIDER DE SOPORTE)
* Julio Andrés Poveda Gómez - código: 201424179 (LIDER DE CALIDAD)
* Juan Pablo Gonzalez P. - código:201424703 (LIDER)
* Sofia Hernandez - código: 201414100 (LIDER DE DESARROLLO)
* Maria Isabel Arévalo - código:201415326 (LIDER DE PLANEACION)
 
## Reglas del grupo
* El respeto hacia los demás integrantes del grupo es fundamental.
* Cada integrante es responsable de realizar las tareas semanales programadas.
* En caso de no poder asistir a una reunión, la persona debe comentarle al líder y enterarse de todo lo que ocurrió en la reunión.
* Se realizarán reuniones semanales para compartir los avances en el proyecto.

## Objetivos del grupo
Éste es nuestro objetivo del proyecto:
* Realizar un producto de calidad siguiendo el proceso de desarrollo de software expuesto en clase (análisis, diseño, construcción).

Éstos son nuestro objetivos para el ciclo 1:
* Identificar y especificar los requerimientos funcionales y no funcionales del enunciado del proyecto.
* Documentar los casos de uso de la aplicación.



## Cronograma de trabajo
### SEMANA 1 - 22-28 DE ENERO
Actividades                | Duración | Viernes 22 | Sábado 23 | Domingo 24 | Lunes 25 | Martes 26 | Miércoles 27 | Jueves 28
:---------------------:|:--------:|:-------:|:------:|:-------:|:-----:|:------:|:---------:|:--------:
UML                        |     1H   | Ricardo, Juan P., Sofía, Julio, Rafael | Maria | | | | |   
Talleres Html CSS          |          | Juan P., Sofía | Ricardo, María, Julio, Rafael | | | | |
Consolidación UML          | 2H (1-3) |         |        | Todos   | | | |
Casos de uso               |   1H     |         |        | María   |  Individual (Todos)| | |                  
Consolidación casos de Uso | 2H (1-3) |         |        | Sofía   |       | Todos  | |
Subir el trabajo           |          |         |        |         |       |        | Juan P.   |
Planear siguiente semana   |    1H    |         |        |         |       |        |           | Todos

### SEMANA 2 - 29 DE ENERO - 4 DE FEBRERO
Actividades                | Duración | Viernes 29 | Sábado 30 | Domingo 31 | Lunes 1 | Martes 2 | Miércoles 3 | Jueves 4
:---------------------:|:--------:|:-------:|:------:|:-------:|:-----:|:------:|:---------:|:--------:
 Escribir en HTML y CSS la página principal de `misvacaciones`                       |     1H   | Ricardo, Juan P., Sofía, Julio, Rafael | Maria | | | | |   
Planear siguiente semana   |    1H    |         |        |         |       |        |           | Todos

## Descripción tareas semanales:
Para la semana del 1 de Febrero, la principal tarea para todos los integrantes del grupo es escribir el código en HTML y CSS de la parte de la página web que a cada uno se le asignó:

* Página de inicio (creación de usuario) - Juan Pablo Gonzáles
* Página de crear itinerario - Rafael Cárdenas
* Página principal de itinerario (buscar continente y ciudad) - Maria Isabel Arévalo
* Página visualizar itinerarios - Julio Poveda
* Página de comunidad - Ricardo Ángel
* Página de recuerdos - Sofía Hernandez

## DOCUMENTACIÓN DEL PROYECTO
### 1. UML consolidado
[UML consolidado](https://api.genmymodel.com/projects/_eCMqoL-OEeWkXZVdRuuz2A/diagrams/_eCNRs7-OEeWkXZVdRuuz2A/jpeg)

### 2. Diagrama de casos de uso
Nuestro grupo identificó los siguientes casos de uso:

* Iniciar sesión (JUAN PABLO):

Definición Caso de Uso |      |  
:---------------------:|:--------:|
Nombre caso de uso: |   LogIn              | 
Actor: |        Usuario      | 
Resumen:|     El usuario entra a sus cuenta de GoTravel       | 
Precondición|       Debe tener una cuenta       | 
Curso básico de eventos: |1. Escribe la informacion solicitada        | 
                         |2. Se cambia la pestana para que se muestre el profile de la persona     | 
Postcondición: |       no tiene       | 
Caminos de excepción: |     puede que la cuenta no exista o que el usuario olvide la clave        |




* Editar perfil (JUAN PABLO):

Definición Caso de Uso |       |  
:---------------------:|:--------:|
Nombre caso de uso: |     SignUp       | 
Actor: |     Usuario      | 
Resumen:|      crea una cuenta      | 
Precondición|       tener email       | 
Curso básico de eventos: |1. llenar los datos solicitados        | 
                         |2. enviar los datos para que el sistema los guarde      | 
Postcondición: |      iniciar sesion        | 
Caminos de excepción: |      email invlido o que algun campo falte por llenar       |

Adjuntar borrador de pantalla

* Crear un itinerario (JUAN PABLO):

Definición Caso de Uso |      |  
:---------------------:|:--------:|
Nombre caso de uso: |     Editar Perfil        | 
Actor: |      Usuario       | 
Resumen:|       cambia ciertos aspectos de la informacion personal como lo es la foto de perfil     | 
Precondición|     Debe tener una cuenta        | 
Curso básico de eventos: |1. selecciona la opcion de editar perfil       | 
                         |2. cambia la informacion y guarda, de lo contrario se deja en el estado incial      | 
Postcondición: |    se cambia la informacion      | 
Caminos de excepción: |   no se pudo cambiar la inormacion porque hubo un problema o no era valido    |

Adjuntar borrador de pantalla

* Crear un itinerario (RICARDO):

Definición Caso de Uso |    editar itinerario  |  
:---------------------:|:--------:|
Nombre caso de uso: |    Editar Itinerario             | 
Actor: |    Viajero             | 
Resumen:|          El viajero puede editar un itinerario       | 
Precondición|   EL itinerario ya existe              | 
Curso básico de eventos: |1. El viajero presiona el botón de editar itinerario                 | 
                         |2. El viajero puede añadir elementos adicionales al itinerario o eliminar elementos o cambiarlos                 | 
Postcondición: |        El itinerario ha sido editado         | 
Caminos de excepción: |                 |

Adjuntar borrador de pantalla

* Editar un itinerario (RICARDO)

Definición Caso de Uso |      |  
:---------------------:|:--------:|
Nombre caso de uso: |  Crear nuevo itinerario    | 
Actor: |    Viajero             | 
Resumen:|           EL usuario crea un nuevo itinerario      | 
Precondición|   El usuario existe   | 
Curso básico de eventos: |1. El usuario presiona el botón de crear itinerario                | 
                         |2. EL usuario agrega eventos en una linea de tiempo             | 
Postcondición: |    El usuario tiene un itinerario más añadido            | 
Caminos de excepción: |                 |

Adjuntar borrador de pantalla

* Eliminar un itinerario (RICARDO)

Definición Caso de Uso |      |  
:---------------------:|:--------:|
Nombre caso de uso: |      Eliminar itinerario           | 
Actor: |           viajero      | 
Resumen:|              El viajero puede eliminar un itinerario   | 
Precondición|              El itinerario existe   | 
Curso básico de eventos: |1. EL viajero presiona el botón de eliminar itinerario                 | 
                         |2. ...                 | 
Postcondición: |           el itinerario ha sido eliminado       | 
Caminos de excepción: |                 |

Adjuntar borrador de pantalla

* Calificar una actividad (MARÍA)

Definición Caso de Uso |      |  
:---------------------:|:--------:|
Nombre caso de uso: |                 | 
Actor: |                 | 
Resumen:|                 | 
Precondición|                 | 
Curso básico de eventos: |1. ...                 | 
                         |2. ...                 | 
Postcondición: |                 | 
Caminos de excepción: |                 |

Adjuntar borrador de pantalla

* Buscar actividad (MARÍA)

Definición Caso de Uso |      |  
:---------------------:|:--------:|
Nombre caso de uso: |                 | 
Actor: |                 | 
Resumen:|                 | 
Precondición|                 | 
Curso básico de eventos: |1. ...                 | 
                         |2. ...                 | 
Postcondición: |                 | 
Caminos de excepción: |                 |

Adjuntar borrador de pantalla

* Añadir recuerdo (SOFÍA)

Definición Caso de Uso |      |  
:---------------------:|:--------:|
Nombre caso de uso: |                 | 
Actor: |                 | 
Resumen:|                 | 
Precondición|                 | 
Curso básico de eventos: |1. ...                 | 
                         |2. ...                 | 
Postcondición: |                 | 
Caminos de excepción: |                 |

Adjuntar borrador de pantalla

* Ver otros itinerarios (SOFÍA)

Definición Caso de Uso |      |  
:---------------------:|:--------:|
Nombre caso de uso: |                 | 
Actor: |                 | 
Resumen:|                 | 
Precondición|                 | 
Curso básico de eventos: |1. ...                 | 
                         |2. ...                 | 
Postcondición: |                 | 
Caminos de excepción: |                 |

Adjuntar borrador de pantalla

* Ver timeline (RAFAEL)

Definición Caso de Uso |      |  
:---------------------:|:--------:|
Nombre caso de uso: |       ver timeline          | 
Actor: |     usuario            | 
Resumen:|     El usuario selecciona un itinerario y puede ver este itinerario como una linea de tiempo.            | 
Precondición|    El usuario debe haber creado un itinerario.             | 
Curso básico de eventos: |1. El usuario selecciona un itinerario                | 
                         |2. el usuario selecciona la opción de ver timeLine               | 
Postcondición: |      El sistema actualiza el timeLine cada vez que se hacen cambios en el itinerario al que pertenece el timeLine.           | 
Caminos de excepción: |     1. si el usuario no ha creado un itinerario no puede observar ningún timeLine             |

Adjuntar borrador de pantalla

* Ver itinerario como mapa (RAFAEL)

Definición Caso de Uso |      |  
:---------------------:|:--------:|
Nombre caso de uso: |    Ver itinerario en mapa             | 
Actor: |         Usuario        | 
Resumen:|       El usuario puede observar todos los eventos y actividades que se encuentran en su itinerario en una mapa de google.           | 
Precondición|    El usuario debe haber creado un itinerario y haber registrado 1 o mas actividades | 
Curso básico de eventos: |1.el usuario selecciona un itinerario                 | 
                         |2.el usuario agrega una actividad al itinerario      |
                         |3.el sistema actualiza el mapa   | 
                         |4.el usuario observa la localización de su evento o actividad en el mapa          | 
Postcondición: |       El sistema   actualiza el mapa cada vez que se agregue una actividad al itinerario        | 
Caminos de excepción: |         El usuario supera la cantidad de puntos que ofrece el Api de google Maps        |

Adjuntar borrador de pantalla

* Comentar sobre una actividad (JULIO)

Definición Caso de Uso |      |  
:---------------------:|:--------:|
Nombre caso de uso: |Comentar sobre una actividad                 | 
Actor: |Usuario                 | 
Resumen:|El usuario selecciona una actividad de un itinerario, y luego escribe su comentario en el campo de texto localizado abajo de la descripción de la actividad. Para finalizar, el usuario oprime el botón enviar.                 | 
Precondición|El usuario debe haber registrado la actividad que quiere comentar en uno de sus itinerarios.               | 
Curso básico de eventos: |1. El usuario selecciona una actividad de uno de sus itinerarios.|
 |2. El usuario escribe en el campo de texto que se encuentra abajo de la descripción de la actividad.             | 
 |3. El usuario oprime el botón enviar.                | 
 |4. El sistema actualiza el foro de comentarios.                | 
Postcondición: |El sistema refresca el foro de comentarios con lo que escribió el usuario de la actividad seleccionada.             | 
Caminos de excepción: |1. Si el usuario no escribe caracteres válidos en el campo de texto (no se aceptan símbolos especiales y números), se desplegará un mensaje en la pantalla informándole que debe escribir caracteres válidos.|
 |2. Si el usuario escribe más de 100 palabras, se desplegará un mensaje en la pantalla informándole que se extendió del límite de palabras permitidas.                 | 

[Diagrama caso de uso - comentar sobre una actividad](https://api.genmymodel.com/projects/_Fnp14MRFEeW5d911SSL6xw/diagrams/_Fnqc8sRFEeW5d911SSL6xw/jpeg)