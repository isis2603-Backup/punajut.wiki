Nuestro grupo identificó los siguientes casos de uso:

*[Login](https://github.com/Uniandes-isis2603-201520/punajut/wiki/Login)
*[Editar perfil](https://github.com/Uniandes-isis2603-201520/punajut/wiki/Editar%20perfil)
*[Crear un itinerario](https://github.com/Uniandes-isis2603-201520/punajut/wiki/Crear un itinerario)

* Iniciar sesión

Definición Caso de Uso |Autor: Juan Pablo González|  
:---------------------:|:--------:|
Nombre caso de uso: |   01 - LogIn              | 
Actor: |        Usuario      | 
Resumen:|     El usuario entra a sus cuenta de GoTravel       | 
Precondición|       Debe tener una cuenta       | 
Curso básico de eventos: |1. Escribe la informacion solicitada        | 
                         |2. Se cambia la pestana para que se muestre el profile de la persona     | 
Postcondición: |       no tiene       | 
Caminos de excepción: |     puede que la cuenta no exista o que el usuario olvide la clave        |

[Borrador pantalla](http://fotos.subefotos.com/e24d088836ec4b76ada7601153344c1do.jpg)


* Registrarse 

Definición Caso de Uso |Autor: Juan Pablo González|  
:---------------------:|:--------:|
Nombre caso de uso: |     02 - SignUp       | 
Actor: |     Usuario      | 
Resumen:|      crea una cuenta      | 
Precondición|       tener email       | 
Curso básico de eventos: |1. llenar los datos solicitados        | 
                         |2. enviar los datos para que el sistema los guarde      | 
Postcondición: |      iniciar sesion        | 
Caminos de excepción: |      email invlido o que algun campo falte por llenar       |

[Borrador Pantalla](http://fotos.subefotos.com/1f46b3843282486af98b062b52ab8b86o.jpg)

* Editar Perfil

Definición Caso de Uso |Autor: Juan Pablo González|  
:---------------------:|:--------:|
Nombre caso de uso: |     03 - Editar Perfil        | 
Actor: |      Usuario       | 
Resumen:|       cambia ciertos aspectos de la informacion personal como lo es la foto de perfil     | 
Precondición|     Debe tener una cuenta        | 
Curso básico de eventos: |1. selecciona la opcion de editar perfil       | 
                         |2. cambia la informacion y guarda, de lo contrario se deja en el estado inicial      | 
Postcondición: |    se cambia la informacion      | 
Caminos de excepción: |   no se pudo cambiar la informacion porque hubo un problema o no era valido    |

 borrador de pantalla

* Añadir evento al Itinerario

Definición Caso de Uso |Autor: Rafael Cardenas|  
:---------------------:|:--------:|
Nombre caso de uso: |    04 - Añadir evento al Itinerario             | 
Actor: |    Viajero             | 
Resumen:|          El viajero puede añadir el evento disponible que desee a su itinerario      | 
Precondición|   EL itinerario ya existe              | 
Curso básico de eventos: |1. El viajero presiona el botón de editar itinerario                 | 
                         |2. El viajero añade eventos al  itinerario   | 
Postcondición: |        El itinerario y su respectiva timeLine han sido actualizado con los nuevos eventos agregados | 
Caminos de excepción: |                 |

[Borrador pantalla](http://fotos.subefotos.com/bca621274887ef1bcd72fb8e4c697e81o.jpg)

* Eliminar evento del Itinerario

Definición Caso de Uso |Autor: Rafael Cardenas|  
:---------------------:|:--------:|
Nombre caso de uso: |    05 - Eliminar evento del Itinerario             | 
Actor: |    Viajero             | 
Resumen:|          El viajero puede eliminar los  evento que se encuentran en su itinerario      | 
Precondición|   EL itinerario ya existe y tiene eventos registrados              | 
Curso básico de eventos: |1. El viajero presiona el botón de editar itinerario                 | 
                         |2. El viajero elimina eventos del itinerario   | 
Postcondición: |        El itinerario y su respectiva timeLine han sido actualizado  | 
Caminos de excepción: |                 |

[Borrador pantalla](http://fotos.subefotos.com/bca621274887ef1bcd72fb8e4c697e81o.jpg)

* Crear nuevo itinerario

Definición Caso de Uso |Autor: Rafael Cardenas|  
:---------------------:|:--------:|
Nombre caso de uso: |  06 - Crear nuevo itinerario    | 
Actor: |    Viajero             | 
Resumen:|           EL usuario crea un nuevo itinerario      | 
Precondición|   El usuario existe   | 
Curso básico de eventos: |1. El usuario presiona el botón de crear itinerario                | 
                         |2. EL usuario agrega eventos en una linea de tiempo             | 
Postcondición: |    El usuario tiene un itinerario más añadido y la respectiva timeline del itinerario            | 
Caminos de excepción: |                 |

[Borrador pantalla](http://fotos.subefotos.com/78c703e2143329e3ba99d2600f8a1817o.jpg)

* Eliminar un itinerario

Definición Caso de Uso |Autor: Rafael Cardenas|  
:---------------------:|:--------:|
Nombre caso de uso: |      07 - Eliminar itinerario           | 
Actor: |           viajero      | 
Resumen:|              El viajero puede eliminar un itinerario   | 
Precondición|              El itinerario existe   | 
Curso básico de eventos: |1. EL viajero presiona el botón de eliminar itinerario                 | 
                         |2. ...                 | 
Postcondición: |           el itinerario ha sido eliminado junto a su respectiva timeLine      | 
Caminos de excepción: |                 |

[Borrador  pantalla](http://fotos.subefotos.com/537b8b679f729a5b15d2d31b3e49737bo.jpg)

* Calificar una actividad

Definición Caso de Uso |Autora: María Arévalo|  
:---------------------:|:--------:|
Nombre caso de uso: |    08 - Calificar una actividad             | 
Actor: |          Viajero       | 
Resumen:|   El viajero puede calificar de 1 a 5 un evento              | 
Precondición|   Evento existente            | 
Curso básico de eventos: |1. El viajero busca el evento a calificar                 | 
                         |2. El viajero escoger la calificación de 1 a 5              | 
                         |3. Si habían calificaciones preexistentes, la actual se promedia con las demás           | 
                         |4. Calificación del evento actualizada             | 
Postcondición: |    Evento con nueva calificación             | 
Caminos de excepción: |   Evento inexistente         |

borrador de pantalla

* Buscar actividad

Definición Caso de Uso |Autora: María Arévalo|  
:---------------------:|:--------:|
Nombre caso de uso: |    09 - Buscar actividad             | 
Actor: |   Viajero              | 
Resumen:|    El viajero busca una actividad de su interés             | 
Precondición|                 | 
Curso básico de eventos: |1. El viajero escoge a ciudad de interés                | 
                         |2. El viajero escoge el tipo de evento                 | 
                         |3. El viajero escoger la actividad preferida de las sugeridas por la pagina            | 
Postcondición: |   El viajero puede ver una actividad realizada en una ciudad con sus respectivos detalles              | 
Caminos de excepción: |  Actividad inexistentes según los requerimientos del viajero              |

[Borrador pantalla](http://fotos.subefotos.com/ee8e5cb50f027c47050a93aa724dbb32o.jpg)   
[Borrador pantalla](http://fotos.subefotos.com/d2e90d43dc497a51ce5b5378e40f1f30o.jpg)

* Añadir recuerdo

Definición Caso de Uso |Autora: Sofía Hernandez|  
:---------------------:|:--------:|
Nombre caso de uso: | 10 -                 | 
Actor: |                 | 
Resumen:|                 | 
Precondición|                 | 
Curso básico de eventos: |1. ...                 | 
                         |2. ...                 | 
Postcondición: |                 | 
Caminos de excepción: |                 |

[Borrador pantalla](http://fotos.subefotos.com/079b3c19423c23d88202364d32d6b22bo.jpg)

* Ver otros itinerarios

Definición Caso de Uso |Autora: Sofía Hernandez|  
:---------------------:|:--------:|
Nombre caso de uso: |          11 -        | 
Actor: |                 | 
Resumen:|                 | 
Precondición|                 | 
Curso básico de eventos: |1. ...                 | 
                         |2. ...                 | 
Postcondición: |                 | 
Caminos de excepción: |                 |

[Borrador pantalla](http://fotos.subefotos.com/312ff1bcdebc82c198e2db1171e49f02o.jpg)

* Ver timeline

Definición Caso de Uso |Autor: Rafael Cárdenas|  
:---------------------:|:--------:|
Nombre caso de uso: |       12 - ver timeline          | 
Actor: |     usuario            | 
Resumen:|     El usuario selecciona un itinerario y puede ver este itinerario como una linea de tiempo.            | 
Precondición|    El usuario debe haber creado un itinerario.             | 
Curso básico de eventos: |1. El usuario selecciona un itinerario                | 
                         |2. el usuario selecciona la opción de ver timeLine               | 
Postcondición: |      El sistema actualiza el timeLine cada vez que se hacen cambios en el itinerario al que pertenece el timeLine.           | 
Caminos de excepción: |     1. si el usuario no ha creado un itinerario no puede observar ningún timeLine             |

borrador de pantalla

* Ver itinerario como mapa

Definición Caso de Uso |Autor: Rafael Cárdenas|  
:---------------------:|:--------:|
Nombre caso de uso: |    13 - Ver itinerario en mapa             | 
Actor: |         Usuario        | 
Resumen:|       El usuario puede observar todos los eventos y actividades que se encuentran en su itinerario en una mapa de google.           | 
Precondición|    El usuario debe haber creado un itinerario y haber registrado 1 o mas actividades | 
Curso básico de eventos: |1.el usuario selecciona un itinerario                 | 
                         |2.el usuario agrega una actividad al itinerario      |
                         |3.el sistema actualiza el mapa   | 
                         |4.el usuario observa la localización de su evento o actividad en el mapa          | 
Postcondición: |       El sistema   actualiza el mapa cada vez que se agregue una actividad al itinerario        | 
Caminos de excepción: |         El usuario supera la cantidad de puntos que ofrece el Api de google Maps        |

[Borrador pantalla](http://fotos.subefotos.com/bca621274887ef1bcd72fb8e4c697e81o.jpg)

* Comentar sobre una actividad

Definición Caso de Uso |Autor: Julio Poveda|  
:---------------------:|:--------:|
Nombre caso de uso:|14 - Comentar sobre una actividad                 | 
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

Borrador pantalla

* Ver recuerdos

Definición Caso de Uso |Autor: Sofía Hernández|  
:---------------------:|:--------:|
Nombre caso de uso: |   15 - Ver recuerdos              | 
Actor: |        Usuario      | 
Resumen:|     El usuario crea un nuevo recuerdo, es decir, un album al que puede agregar fotos y/o videos de sus viajes.     | 
Precondición|       Debe haber creado al menos un itinerario       | 
Curso básico de eventos: |1. Escribe la informacion solicitada        | 
                         |2. Se cambia la pestana para que se muestre el profile de la persona     | 
Postcondición: |       no tiene       | 
Caminos de excepción: |     puede que la cuenta no exista o que el usuario olvide la clave        |

[Borrador pantalla](http://fotos.subefotos.com/0bb42f5fd33ef666ac63b3f1809f0283o.jpg)

[Diagrama caso de uso - comentar sobre una actividad](https://api.genmymodel.com/projects/_Fnp14MRFEeW5d911SSL6xw/diagrams/_Fnqc8sRFEeW5d911SSL6xw/jpeg)