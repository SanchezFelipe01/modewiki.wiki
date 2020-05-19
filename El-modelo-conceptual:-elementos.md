# Elementos en el diseño

Para empezar a modelar bases de datos, en el diseño lógico se han definido _elementos_ que permiten manipular la información y así poder representar una gran variedad de situaciones reales, estos elementos son especificados para el modelo conceptual ([_ver paso 2 del proceso global para el diseño de una base de datos_](https://github.com/SanchezFelipe01/modewiki/wiki/El-Proceso-global-para-el-diseño-de-una-base-de-datos)).

A modo de ilustración de este modelo, se desarrollará una aproximación (basada en suposiciones) y a conveniencia, del sistema de información que usa la plataforma de reproducción de música online **Spotify**, y del cual también se extraerá la información pertinente para el desarrollo de un modelo relacional.

***

### Entidades

Una _entidad_ es una representación de un objeto o un protagonista participantes de la situación a modelar y de la cual se solicita guardar información y además se pueden identificar de manera única. En el contexto de las bases de datos cuando este objeto o protagonista "existe" por si mismo, es decir, no depende de otros para poder guardar su información, es considerado como una entidad _Fuerte_. En general la mayoría de objetos o protagonistas que se presentan en una situación real pueden ser considerados entidades fuertes. 

Una persona, un auto, una oficina, son ejemplos de posibles entidades.

* #### Entidades débiles
   
   Existe un tipo particular de entidad, esta no puede identificarse de manera única por sí sola. Necesita de otra entidad 
   para existir e identificarse, a esta entidad se le considera como _débil_.

      **Estándar:**  El nombre de las entidades inicia con letra MAYÚSCULA.
          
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

### Ejemplo: Sistema de información para la plataforma de streaming SPOTIFY

Spotify es una plataforma que permite a las personas poder reproducir música de manera tanto online como offline (esto dependiendo del plan o tipo de cuenta que tenga el usuario, bien sea PREMIUM o GRATIS). Antes de poder usar una cuenta, cada persona que se registra en Spotify debe tener asociada una información personal como nombre y email (el cual permite enviarle actualizaciones de interés) cada cuenta única asociada a una persona debe tener un usuario y una contraseña, la cual no solo le permite guardar y almacenar contenido en una o varias playlist, sino que también le permite asociarla a uno o más dispositivos en particular. Las playlist se componen de canciones las cuales han sido publicadas previamente por artistas en una fecha determinada. Finalmente, Spotify permite compartir contenido y mantenerse conectado con otras personas, es por eso que una persona puede seguir a una o más personas.

Teniendo en Cuenta el ejemplo de ilustración, a continuación se menciona algunas de las siguientes entidades participantes, cada una de las cuales almacena información de interés:
* _Cuenta_
* _Artista_
* _Canción (entidad débil)_

Para la entidad cuenta se pueden listar tres atributos puntuales:
   * _usuario (llave primaria):_ Este es el identificador de la cuenta. Dos cuentas no pueden tener el mismo usuario.
   * _contraseña:_ Cada cuenta de **Spotify** tiene una contraseña para poder acceder a ella.
   * _tipo:_ Las cuentas pueden ser gratuitas o premium, dependiendo de esto se ofrecen diferentes funciones a los usuarios.
