# La notación de Chen

Esta notación fue propuesta por Peter Chen y es una de las más populares en el mundo para ilustrar el diseño lógico de las bases de datos relacionales.

1. #### Entidades

   Las entidades en esta notación se representan mediante rectángulos con su nombre dentro de ellos. 

   ![Entidad](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/entidad.jpg)

   Las entidades débiles se presentan con dos rectángulos encerrando el nombre de la entidad.

   ![Entidad débil](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/entidad_debil.jpg)

       Estándar:

       Recuerda que los nombres de las relaciones empiezan con letra mayúscula y siempre deben estar en singular.

2. #### Atributos

   Los atributos se pitan como elipses que contienen en su interior el nombre y están unidos a su entidad mediante una 
   línea.

   ![Entidad-atributo](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/entidad-atributo.jpg)

   Las llaves o claves primarias son atributos que tienen su nombre subrayado.

   ![Entidad-llave](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/entidad-llave.jpg)

       Estándar:

       Los atributos se escriben en minúscula y deben ser concisos y claros.

3. #### Relaciones

   Las relaciones se representan con rombos que unen a las entidades que participan en la relación. Una entidad se puede 
   relacionar con otra en un __relación binaria__ , con varias en una __relación n-aria__ y con ella misma en un tipo de 
   relación llamada __relación recursiva.__

   * Relación binaria:

     ![Relación binaria](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/relacion_binario.jfif)

   * Relación n-aria(ternaria):

     ![Relación n-aria](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/relacion_naria.jfif)

   * Relación recursiva:

     ![Relación recursiva](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/relacion_recursiva.jpg)



4. #### Cardinalidades

   La cardinalidad se representa con un numero (o letra) a cada extremo de la relación.

   La notación de Peter Chen nos permite construir relaciones **De 1 a 1**, **De 1 a muchos** y **De muchos a muchos.**

   * Relación de 1 a 1:  

     ![1 to 1](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/1to1.jpg)

   * Relación de 1 a muchos:

     ![Relación 1 a muchos](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/1ton.jpg)

   * Relación de muchos a muchos:

     ![n to n](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/nton.jpg)

5. #### Participación

   Para ilustrar la idea de participación se usará la anterior relación de 1 a muchos. Las entidades que son opcionales 
   presentan un circulo blanco en la linea que las une al rombo que representa la relación.

     ![participación](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/1ton.jpg)     

    En este ejemplo, la __Cuenta__ es la entidad mandatoria debido a que esta debe existir para poder crear las playlists.

6. #### Roles

   El rol de una entidad en una relación se muestra al poner este sobre la linea que une la entidad con la relación. Por 
   ejemplo, en una relación recursiva:

     ![rol-relacion_recursiva](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/relacion_recursiva.jpg)

   La persona con el rol de __seguidor__ sigue a la persona con el rol __seguido.__ 

       Recomendación:
       A la hora de crear una base de datos no es buena idea tener relaciones en donde ambas entidades sean mandatorias 
       debido a que esto imposibilitaría la creación de instancias de ambas entidades.
   