# ¿Qué es SQL?

__SQL__ (Structured Query Language) es un lenguaje para la consulta y administración de la información almacenada un bases de datos. __SQL__ permite realizar operaciones como:

   * Consulta de información
   * Inserción de nuevos datos
   * Actualización de información
   * Eliminación de datos


## ¿Por qué usar SQL?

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



## Sintaxis de SQL

A continuación se muestran las instrucciones para las operaciones básicas en __SQL__, se debe tener en cuenta que estas instrucciones pueden variar dependiendo del dialecto que se use.

### Crear Tablas

Vamos a crear una tabla para la entidad __PlayList.__ La instrucción es muy simple y muy similar al lenguaje natural:

       CREATE TABLE PlayList(

       );

Esta tabla esta incompleta puesto que aun falta sus atributos. Ahora se definirán algunos para esta tabla.

      Recuerda...
      Se debe poner punto y coma (';') una vez termine la instrucción.

### Definir Atributos

Según nuestro ejemplo, la entidad PlayList posee dos atributos: __id__ (su clave primaria) y __nombre.__ Vamos a incluir estos dentro de la declaración de la tabla:

       CREATE TABLE PlayList(
         id      CHAR(4 CHAR) NOT NULL,
         nombre  VARCHAR(30 CHAR) NOT NULL,
       );

Al definir atributos estos se deben listar dentro de su respectiva tabla, colocando el nombre del atributo seguido de su tipo de dato. Adicionalmente se pueden agregar restricciones a los atributos como se muestra en el ejemplo, la etiqueta _NOT NULL_ indica que dichos atributos no deben permitir valores nulos.

       Recuerda...
       Una vez terminada la declaración de un atributo se debe poner una coma (',') para poder declarar el siguiente atributo.

### Definir Llaves primarias

El atributo __id__ de la tabla _PlayList_ aun no está asignado como _clave primaria_ de la tabla. Para definir este atributo como _clave primaria_ se usa la siguiente instrucción después de la creación de la tabla:

       ALTER TABLE PlayList ADD CONSTRAINT PlayList_pk PRIMARY KEY ( id );


### Insertar información dentro de un Tabla

Una vez nuestra tabla este creada, podemos insertar registros en ella. Para ello se usa la instrucción INSERT:

      INSERT INTO PlayList Values ('P001', 'Música Pop');

Después de ejecutar esta línea la tabla PlayList tendrá un registro identificado mediante el _id = 'P001'_.

| id | nombre | 
| ----------- | ----------- | 
| P001| Música Pop | 

Es importante aclara que la anterior instrucción solo funcionará correctamente si se le pasan los datos en el orden adecuado, es decir, como al momento de crear la tabla declaramos primero el atributo _id_ y luego el atributo _nombre_ entonces a la hora de insertar debemos pasar los atributos en ese mismo orden. De no hacer esto podría ocurrir un error, como por ejemplo asignar una cadena de caracteres a un atributo de tipo INTERGER.

Para evitar esto, podemos modificar un poco la instrucción INSERT. Crearemos una entidad __Prueba__ para dar el ejemplo:

       CREATE TABLE Prueba(
         campo1 VARCHAR(30 CHAR) NOT NULL,
         campo2 VARCHAR(30 CHAR),
         campo3 VARCHAR(30 CHAR),
         campo4 VARCHAR(30 CHAR),
         campo5 VARCHAR(30 CHAR),
       );

       ALTER TABLE Prueba ADD CONSTRAINT Prueba_pk PRIMARY KEY ( campo1 );

Ahora usamos al instrucción INSERT para agregar un registro:

       INSERT INTO Prueba Values ('atributo1', 'atributo2', 'atributo3', 'atributo4', 'atributo5');

La tabla Prueba se ve así:

| campo1 | campo2 | campo3 | campo4 | campo5 | 
| ----------- | ----------- | ----------- | ----------- | ----------- |
| atributo1 | atributo2 | atributo3 | atributo4 | atributo5 |


Ahora supongamos que queremos añadir un registro solo con CAMPO1 y CAMPO3. Se usa INSERT de la siguiente manera:

       INSERT INTO Prueba (campo1, campo3) VALUES ('atributo11', 'atributo33');


Luego la tabla queda así: 

| campo1 | campo2 | campo3 | campo4 | campo5 | 
| ----------- | ----------- | ----------- | ----------- | ----------- |
| atributo1 | atributo2 | atributo3 | atributo4 | atributo5 |
| atributo11 |  | atributo33 | | |


### Consultar información en Tablas

Para consultar registro previamente creados se emplea la palabra clave __SELECT.__ Vamos a crear algunos registros en la tabla PlayList para ver el funcionamiento de __SELECT.__ La palabra clave __WHERE__ también es muy importante aquí.

       INSERT INTO PlayList Values ('P002', 'Rock');
       INSERT INTO PlayList Values ('P003', 'Clasicos');
       INSERT INTO PlayList Values ('P004', 'Mix');


La tabla se vería así:

| id | nombre | 
| ----------- | ----------- | 
| P001 | Música Pop | 
| P002 | Rock |
| P003 | Clasicos |
| P004 | Mix |


       SELECT * FROM PlayList;

Bajo esta instrucción, SQL nos devuelve todos los registros de la tabla _PlayList:_

| id | nombre | 
| ----------- | ----------- | 
| P001 | Música Pop | 
| P002 | Rock |
| P003 | Clasicos |
| P004 | Mix |


Empleemos la palabra clave __WHERE__:

       SELECT * FROM PlayList WHERE id = 'P001';

Ahora usamos un filtro, SQL nos retorna el registro con _id = 'P001'_

| id | nombre | 
| ----------- | ----------- | 
| P001 | Música Pop |


Podemos filtrar por varias condiciones mediante la palabra clave __AND__:

       SELECT * FROM PlayList WHERE id = 'P002' AND nombre = 'Rock';

Obtenemos:

| id | nombre | 
| ----------- | ----------- | 
| P002 | Rock |

(En este caso usar varios filtros no es muy útil debido a que la entidad solo tiene dos atributos)

Por último, __SELECT__ también retorna los campos que le solicitemos:

       SELECT nombre FROM PlayList;

| nombre | 
| ----------- | 
| Música Pop | 
| Rock |
| Clasicos |
| Mix |

### Actualizar información de una Tabla

Para actualizar un atributo de un registro usaremos las palabras clave __UPDATE, SET__ y __WHERE.__ Supongamos que deseamos cambiar el nombre de la PlayList 'Música Pop' a simplemente 'Pop', se hace así:

       UPDATE PlayList SET nombre = 'Pop' WHERE id = 'P001';

Se muestra la tabla después de ejecutada la instrucción:

| id | nombre |                                              
| ----------- | ----------- |                                 
| P001 | Pop |                                         
| P002 | Rock |
| P003 | Clasicos |
| P004 | Mix |


### Eliminar Registros en Tablas

La palabra clave __DELETE__ es la encargada de borrar registros de un tabla especifica.

       DELETE FROM PlayList WHERE id = 'P002';

El resultado es:


| id | nombre |                                              
| ----------- | ----------- |                                 
| P001 | Pop |                                         
| P003 | Clasicos |
| P004 | Mix |

