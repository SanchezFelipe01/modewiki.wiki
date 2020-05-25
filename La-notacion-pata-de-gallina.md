# La notación Pata de Gallina

La notación pata de gallina es ampliamente conocida y es usada principalmente en productos Oracle. Su nombre se debe a la forma como denota la cardinalidad en sus relaciones.

Al igual que en la [Notación de Chen](https://github.com/SanchezFelipe01/modewiki/wiki/La-notacion-de-chen) se usará el ejemplo de la plataforma de música online __Spotify__

1. ### Entidades

   Al igual que la notación de Chen, las entidades se representan mediante rectángulos, con la diferencia de que el nombre 
   de la entidad va centrado en la parte superior de la figura. La entidad __Cuenta__ (sin atributos aun) se pinta de la siguiente manera:

     ![Entidad](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/CF_entidad.jpg)
   
   Las entidades débiles se diferencian mediante la existencia de la **clave primaria** como veremos a continuación.

2. ### Atributos

   Los atributos en esta notación se ubican en el interior de su entidad en forma de lista, uno bajo el otro. La llave 
   primaria de la entidad tiene un asterisco ('*') antes de su nombre. La ausencia de esta llave indica que la entidad es 
   una **Entidad débil.**

     ![Entidad-atributos](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/CF_entidad-atributos.jpg)

   La presencia del atributo __*usuario__ significa que la entidad es _fuerte_ debido a que hay una _llave primaria._

   En este ejemplo, las canciones son __entidades débiles__ ya que el nombre no les basta para identificarse de manera única (necesitan del artista). 

***
Debido a la estructura propia de la notación se integrarán los temas de __Relaciones, Cardinalidad y Participación__ en el siguiente apartado

3. ### Relaciones, Cardinalidad y Participación

   Las relaciones en la notación de Pata de Gallina se indica con una línea que une las dos relaciones participantes. Esta 
   notación no permite relaciones n-arias ni que las relaciones posean atributos. Si se llega presentar alguno de los dos 
   casos, dicha relación se debe convertir en una entidad.

   La siguiente imagen muestra la relación __De 1 mandatorio a muchos opcional__ entre las entidades __Cuenta__ y __PlayList.__ La cuenta es mandatoria debido a que se necesita de una para poder crear playlists.

     ![Relacion](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/CF_relacion.jpg)

   Esta relación es una de __1 mandatoria a muchos opcional__, donde la cuenta es la entidad mandatoria.

   En la notación Pata de Gallina el __círculo blanco__ denota que la entidad es __opcional__, la __línea perpendicular__ 
   a la línea de la relación significa que es __mandatoria.__ Por otro lado, si la línea incide sobre la relación divida 
   en tres líneas pequeñas quiere decir que esa entidad tiene una cardinalidad de __muchos;__ en caso contrario la 
   cardinalidad es 1.

   A continuación se muestran las posibles combinaciones de cardinalidad y participación para la notación de Pata de 
   Gallina:

     ![Combinaciones](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/CF_combinaciones.jpg)
