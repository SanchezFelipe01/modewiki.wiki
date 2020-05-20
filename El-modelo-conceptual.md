# Elementos en el diseño

Para empezar a modelar bases de datos, en el diseño lógico se han definido _elementos_ que permiten manipular la información y así poder representar una gran variedad de situaciones reales, estos elementos son especificados para el modelo conceptual ([_ver paso 2 del proceso global para el diseño de una base de datos_]
(https://github.com/SanchezFelipe01/modewiki/wiki/El-Proceso-global-para-el-diseño-de-una-base-de-datos)).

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
la **Cardinalidad** de una relación describe la cantidad de datos que una entidad puede tener con otra.
"Una persona tiene un libro" es un ejemplo de relación entre la entidad Persona y la entidad Libro, está entidad es **uno a uno** lo que significa que cada persona puede tener en su poseción uno y solo un libro, y viceversa.

Así mismo existen varias relaciones teniendo en cuenta su cardinalidad, por ejemplo: **Un Artista publica 0 o varias Canciones** es una relación de **uno a varios**, esto significa que un mismo **Artista** puede publicar muchas canciones **Canción.** también podemos encontrar relaciones de **muchos a muchos.**

Finalmente la **Existencia** de una relación....