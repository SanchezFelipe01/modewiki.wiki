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

Teniendo en Cuenta el ejemplo de ilustración, a continuación se menciona algunas de las siguientes entidades participantes, cada una de las cuales almacena información de interés:
* _Cuenta_
* _Artista_
* _Canción (entidad débil)_

      **Estándar:**  El nombre de las entidades inicia con letra MAYÚSCULA.     
          
### Atributos

Los atributos especifican la información de la entidad. Son las características puntuales que necesitamos conocer.
Nombre, número de teléfono, dirección, etc. son ejemplos de atributos.

* #### Llave Primaria
   Todos las entidades no débiles deben tener un atributo que las identifique de forma única (dos entidades distintas no 
   pueden tener la misma llave primaria. Puede leer más sobre esto en [Restricciones de integridad](https://github.com/SanchezFelipe01/modewiki/wiki/Las-restricciones-de-integridad:-representaci%C3%B3n)), esa es la 
   función de la llave primaria. Esta se puede diferenciar de los demás atributos dependiendo de la [Notación ](https://github.com/SanchezFelipe01/modewiki/wiki/Definici%C3%B3n-de-modelos-conceptuales:-La-notaci%C3%B3n-de-chen) utilizada.

Para la entidad cuenta vamos a tres atributos:
   * _usuario (llave primaria):_ Este es el identificador de la cuenta. Dos cuentas no pueden tener el mismo usuario.
   * _contraseña:_ Cada cuenta de **Spotify** tiene una contraseña para poder acceder a ella.
   * _tipo:_ Las cuentas pueden ser gratuitas o premium, dependiendo de esto se ofrecen diferentes funciones a los usuarios.

### Relaciones

Las relaciones expresan como las entidades se asocian e interactúan entre sí o como depende una de la otra.
"Una persona tiene un libro" es un ejemplo de relación entre la entidad Persona y la entidad Libro.

Para nuestro ejemplo vamos a definir la siguiente relación: **Un Artista publica 0 o varias Canciones.**

La anterior es una relación **De uno a varios**, esto significa que una entidad **Artista** está relacionado con varias entidades de tipo **Canción.**

También podemos encontrar relaciones **De uno a uno** y **De muchos a muchos.**

Los anteriores tipos representan la **Cardinalidad** de la relación.
