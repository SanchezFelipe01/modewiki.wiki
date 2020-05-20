# Elementos en el diseño

Para empezar a modelar bases de datos, en el diseño lógico se han definido _elementos_ que permiten manipular la información y así poder representar una gran variedad de situaciones reales, estos elementos son especificados para el modelo conceptual ([_ver paso 2 del proceso global para el diseño de una base de datos_](https://github.com/SanchezFelipe01/modewiki/wiki/El-Proceso-global-para-el-diseño-de-una-base-de-datos)).

A modo de ilustración de este modelo, se desarrollará una aproximación (basada en suposiciones) y a conveniencia, del sistema de información que usa la plataforma de reproducción de música online **Spotify**, y del cual también se extraerá la información pertinente para el desarrollo de un modelo relacional.

### Ejemplo: Sistema de información para la plataforma de streaming SPOTIFY

Spotify es una plataforma que permite a las personas poder reproducir música de manera tanto online como offline (esto dependiendo del plan o tipo de cuenta que tenga el usuario, bien sea PREMIUM o GRATIS). Antes de poder usar una cuenta, cada persona que se registra en Spotify debe tener asociada una información personal como nombre y email (el cual permite enviarle actualizaciones de interés) cada cuenta única asociada a una persona debe tener un usuario y una contraseña, la cual no solo le permite guardar y almacenar contenido en una o varias playlist, sino que también le permite asociarla a uno o más dispositivos en particular. Las playlist se componen de canciones las cuales han sido publicadas previamente por artistas en una fecha determinada. Finalmente, Spotify permite compartir contenido y mantenerse conectado con otras personas, es por eso que una persona puede seguir a una o más personas.

Antes de iniciar con el desarrollo y la construcción formal del modelo, es pertinente presentar sus elementos y sus funciones dentro del mismo.

***

### Entidades

Una _entidad_ es una representación de un objeto o un protagonista participantes de la situación a modelar y de la cual se solicita guardar información y además se pueden identificar de manera única. En el contexto de las bases de datos cuando este objeto o protagonista "existe" por si mismo, es decir, no depende de otros para poder guardar su información, es considerado como una entidad _Fuerte_. En general la mayoría de objetos o protagonistas que se presentan en una situación real pueden ser considerados entidades fuertes. 

Una persona, un auto, una oficina, son ejemplos de posibles entidades.

* #### Entidades débiles
   
   Existe un tipo particular de entidad, esta no puede identificarse de manera única por sí sola. Necesita de otra entidad 
   para existir e identificarse, a esta entidad se le considera como _débil_.

      Estándar: El nombre de las entidades inicia con letra MAYÚSCULA.
          
### Atributos

Los atributos especifican la información de la entidad. Son las características puntuales que se necesitan conocer de ella.
Nombre, número de teléfono, dirección, etc. son ejemplos de atributos.

* #### Llave Primaria
   Todos las entidades _Fuertes_ no débiles deben tener un atributo que las identifique de forma única (dos entidades distintas no pueden tener la misma llave primaria. se puede ver más sobre esto en [Restricciones de integridad](https://github.com/SanchezFelipe01/modewiki/wiki/Las-restricciones-de-integridad:-representaci%C3%B3n)), esa es la función de la llave primaria. Esta se puede diferenciar de los demás atributos dependiendo de la [Notación ](https://github.com/SanchezFelipe01/modewiki/wiki/Definici%C3%B3n-de-modelos-conceptuales:-La-notaci%C3%B3n-de-chen) utilizada.

### Relaciones

Las relaciones expresan como las entidades se asocian e interactúan entre sí o como depende una de la otra.
"Una persona tiene un libro" es un ejemplo de relación entre la entidad Persona y la entidad Libro.

Para nuestro ejemplo vamos a definir la siguiente relación: **Un Artista publica 0 o varias Canciones.**

La anterior es una relación **De uno a varios**, esto significa que una entidad **Artista** está relacionado con varias entidades de tipo **Canción.**

También podemos encontrar relaciones **De uno a uno** y **De muchos a muchos.**

Los anteriores tipos representan la **Cardinalidad** de la relación.

## Proceso: como construir un modelo conceptual

A continuación se presenta un proceso recomendado para construir un modelo conceptual paso a paso, este proceso ha sido adaptado en el aula de clase y cabe mencionar que el mismo no es definitivo, por lo tanto no es una obligación seguirlo.

El proceso se compone de los siguientes pasos:

0.**Comprender el objetivo de la aplicación**: con este paso se busca que el diseñador tenga claro el objetivo de la aplicación para que este diseño se haga más fácil y además terminé por satisfacer los requerimientos de la información.

1.**Identificar las entidades**: Identificar aquellos objetos o personas de las cuales se está solicitando guardar información.

       Recomendación: Las entidades se identifican fácilmente con sustantivos en singular, por lo que una buena forma de 
                      empezar es listando todos aquellos sustantivos que tiene. 
       Recomendación: Por cada sustantivo identificar si este representa a un conjunto de objetos o personas cuya 
                          información deba guardarse en la base de datos.
                          Por cada sustantivo identificar si este representa un datos de otro sustantivo (atributo o 
                          dominio (posibles valores).

2.**Identificar las relaciones**: Identificar las diferentes relaciones entre los sustantivos identificados.

       Recomendación: Realizar una matriz de identidades con los sustantivos listados previamente.
       Recomendación: Las relaciones se identifican fácilmente con verbos, por lo que una buena forma es empezar 
       identificando los verbos que mejor describan la forma en la que se relacionan las entidades.
 




 





