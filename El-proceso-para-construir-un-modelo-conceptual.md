A modo de ilustración de un modelo conceptual, se desarrollará una aproximación (basada en suposiciones) y a conveniencia, del sistema de información que usa la plataforma de reproducción de música online **Spotify**, y del cual también se extraerá la información pertinente para el desarrollo de un modelo relacional.

### Ejemplo: Sistema de información para la plataforma de streaming SPOTIFY

Spotify es una plataforma que permite a las personas poder reproducir música de manera tanto online como offline (esto dependiendo del plan o tipo de cuenta que tenga el usuario, bien sea PREMIUM o GRATIS). Antes de poder usar una cuenta, cada persona que se registra en Spotify debe tener asociada una información personal como nombre y email (el cual permite enviarle actualizaciones de interés) cada cuenta única asociada a una persona debe tener un usuario y una contraseña, la cual no solo le permite guardar y almacenar contenido en una o varias playlist, sino que también le permite asociarla a uno o más dispositivos en particular. Las playlist se componen de canciones las cuales han sido publicadas previamente por artistas en una fecha determinada. Finalmente, Spotify permite compartir contenido y mantenerse conectado con otras personas, es por eso que una persona puede seguir a una o más personas.

Antes de iniciar con el desarrollo y la construcción formal del modelo, es pertinente presentar sus elementos y sus funciones dentro del mismo.

### Construir un modelo conceptual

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
 




 





