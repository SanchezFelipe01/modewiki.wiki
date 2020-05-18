# Elementos en el diseño

Para modelar bases de datos se han definido elementos que permiten manejar la información y así modelar una gran variedad de situaciones reales, estos elementos son especificados en el modelo conceptual ([_ver paso 2 del proceso global para el diseño de una base de datos_](https://github.com/SanchezFelipe01/modewiki/wiki/El-Proceso-global-para-el-diseño-de-una-base-de-datos)).

A modo de ilustración de este modelo, desarrollaremos una aproximación (basada en suposiciones) al sistema de información que usa la plataforma de reproducción de música online **Spotify**.

***

### Entidades

Una entidad es una representación de un objeto del cual necesitamos guardar información. Este objeto puede "existir" por si mismo, es decir, no depende de otros. Además, se pueden identificar de manera única.
Una persona, un auto, una oficina, son ejemplos de posibles entidades.

* #### Entidades débiles
   
   Existe un tipo particular de entidad, esta no puede identificarse de manera única por sí sola. Necesita de otra entidad 
   para existir e identificarse.

Teniendo en cuenta el ejemplo de ilustración, a continuación se menciona algunas de las siguientes entidades participantes, cada una de las cuales almacena información de interés:
* _Cuenta_
* _Artista_
* _Canción (entidad débil)_

### Atributos

Los atributos especifican la información de la entidad. Son las características puntuales que necesitamos conocer.
Nombre, número de teléfono, dirección, etc. son ejemplos de atributos.

### Relaciones

Las relaciones expresan como las entidades se asocian o interactúan entre sí o como dependen una de la otra.
"Una persona tiene un libro" es un ejemplo de relación entre la entidad Persona y la entidad Libro.