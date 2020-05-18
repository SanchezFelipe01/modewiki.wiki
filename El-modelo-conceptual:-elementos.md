# Elementos en el diseño

Para modelar bases de datos se han definido elementos que permiten manejar la información y así modelar una gran variedad de situaciones reales.

A modo de ilustración, desarrollaremos una aproximación (basada en suposiciones) al sistema de información que usa la plataforma de música online Spotify.

***

### Entidades

Una entidad es una representación de un objeto del cual necesitamos guardar información. Este objeto puede "existir" por si mismo, es decir, no depende de otros. Además, se pueden identificar de manera única.
Una persona, un auto, una oficina, son ejemplos de posibles entidades.

* #### Entidades débiles
   
   Existe un tipo particular de entidad, esta no puede identificarse de manera única por sí sola. Necesita de otra entidad 
   para existir e identificarse.


Para nuestro ejemplo, usaremos las siguientes entidades, cada una de las cuales almacenará información importante:
* _Cuenta_ 
* _Persona_
* _Playlist_
* _Artista_
* _Canción (entidad débil)_
* _Dispositivo (entidad débil)_

### Atributos

Los atributos guardan la información de la entidad. Son las características que necesitamos conocer.
Nombre, número de teléfono, dirección, etc. son ejemplos de atributos.

### Relaciones

Las relaciones expresan como las entidades se asocian entre sí o como dependen una de otra.
"Una persona tiene un libro" es un ejemplo de relación entre la entidad Persona y la entidad Libro.