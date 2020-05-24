Una vez ha sido construido el modelo conceptual se tienen los elementos necesarios para empezar con la transformación del mismo hacia las tablas SQL. Dicha transformación puede ser descrita por los tres tipos de tablas que esta produce (la ilustración de cada situación se hará basada en el modelo conceptual construido previamente usando SQL):

![Modelo ER](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/modeloER.jpg)

1. Tabla SQL con la misma información de contenido que la entidad original de la cual se deriva: este tipo de transformación ocurre en entidades con relaciones binarias, relaciones binarias recursivas y relaciones n-arias de todas las cardinalidades.

2. Tabla SQL con la llave foránea insertada de la entidad padre: este tipo de transformación ocurre en entidades con relaciones binarias, relaciones binarias recursivas y relaciones n-arias de todas las cardinalidades. La llave foránea de una tabla referencia la llave primaria de la otra tabla con la cual se relaciona.

3. Tabla SQL derivada de una relación con todas las llaves foráneas de todas las entidades en la relación: este tipo de transformación ocurre en relaciones binarias, binarias recursivas y relaciones n-arias con cardinalidad "muchos a muchos". 

### Relación binaria

![binaryrelationship](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/BinaryRelationship.JPG)

| usuario | contraseña | tipo | id |
| ----------- | ----------- | ----------- | ----------- |
| backtojuan | juanjose2002 | GRATIS | P001 |
| sanchezfelipe | felipe2001 | PREMIUM | P027 |

### Relación binaria recursiva

![recursivebinaryrelationship](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/RecursiveBinaryRelationship.JPG)

### Relación n-aria (ternaria)

![n-aryrelationship](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/N-aryTernaryRelationship.JPG)

### Relacion binaria con cardinalidad "muchos a muchos" (M:N) 

![manytomanyrelationship](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/ManyToManyRelationship.JPG)

Puede consultar más acerca de cada patrón exacto de transformación para todas las posibilidades [aquí](https://drive.google.com/open?id=1JtdDRpGrvcCESjbtGSnQFjiMzk4k5nPZ)