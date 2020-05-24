## ¿Qué es SQL?

__SQL__ (Structured Query Language) es un lenguaje para la consulta y administración de la información almacenada un bases de datos. __SQL__ permite realizar operaciones como:

   * Consulta de información
   * Inserción de nuevos datos
   * Actualización de información
   * Eliminación de datos


### ¿Por qué usar SQL?

__SQL__ es un lenguaje que presenta facilidades como:

   * __Fácil de escribir:__ Las instrucciones en código que recibe __SQL__ son muy similares al lenguaje natural, lo cual hace más simple su escritura y su comprensión. Por ejemplo, si queremos crear una tabla debemos usar la instrucción _CREATE TABLE NombreTabla_

   * __Es un lenguaje declarativo:__ El anterior punto se puede considerar como consecuencia de este. Ser un lenguaje declarativo significa que debemos decirle a __SQL__ lo que queremos que haga, más no como hacerlo. El lenguaje se encarga de llevar a cabo la instrucción que se le proporcionó "por debajo de la mesa".

   * __Optimización:__ __SQL__ posee un sistema de indexado que agiliza el proceso de consulta de información. Aunque este indexado puede volver lentos otros procesos como la actualización, los motores de bases de datos definen si usar o no el acceso por medio de indices.

   * __Tipos de valores:__ A la hora de definir los atributos a parte de su nombre se debe especificar el tipo de dato. __SQL__ soporta una gran variedad de tipos de datos, los más comunes son:

      * _CHAR:_ Cadena de caracteres (letras, números, signos, etc) de longitud fija.
      * _VARCHAR:_ Cadena de caracteres (letras, números, signos, etc) de longitud variable.
      * _INTEGER:_ Tipo de dato para representar números enteros.
      * _NUMERIC:_ Se usa para representar números dada un tamaño máximo y cantidad de decimales.
      * _DATETIME:_ Tipo de dato que almacena fechas. 



### Sintaxis de SQL

A continuación se muestran las instrucciones para las operaciones básicas en __SQL__, se debe tener en cuenta que estas instrucciones pueden variar dependiendo del dialecto que se use.

#### Crear Tablas

Vamos a crear una tabla para la entidad __PlayList.__ La instrucción es muy simple y muy similar al lenguaje natural:

       CREATE TABLE PlayList(

       );

Esta tabla esta incompleta puesto que aun falta sus atributos. Ahora se definirán algunos para esta tabla.

#### Definir Atributos

Según nuestro ejemplo, la entidad PlayList posee dos atributos: __id__ (su clave primaria) y __nombre.__ Vamos a incluir estos dentro de la declaración de la tabla:

       CREATE TABLE PlayList(

        id     CHAR(4 CHAR) NOT NULL,
        nombre VARCHAR(30 CHAR) NOT NULL,

       );

#### Definir Llaves primarias

#### Consultar información en Tablas

#### Actualizar información de una Tabla

#### Eliminar Tablas

