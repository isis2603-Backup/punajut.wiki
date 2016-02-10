* Comentar sobre una actividad

Definición Caso de Uso |Autor: Julio Poveda|  
:---------------------:|:--------:|
Nombre caso de uso:|12 - Comentar sobre una actividad                 | 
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
