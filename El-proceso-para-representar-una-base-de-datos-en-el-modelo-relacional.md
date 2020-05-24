A modo de ilustración del modelo relacional, se usará de nuevo el [Ejemplo](https://github.com/SanchezFelipe01/modewiki/wiki/El-proceso-para-construir-un-modelo-conceptual) del sistema de información utilizado por la plataforma de streaming **Spotify**.

![Modelo ER](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/modeloER.jpg)

## Esquema Relacional

Un esquema relacional lista todas las relaciones en una base de datos.

DB={Persona, Dispositivo, Cuenta, Playlist, Canción, Artista}

Persona={**email**, nombre_persona, **email_seguido**}

Dispositivo={tipo_dispositivo}

Cuenta={**usuario**, contraseña, tipo_cuenta, **id_playlist**}

Vinculación={**email**,**tipo_dispositivo**,**usuario**}

Playlist={**id_playlist**,nombre_playlist}

Canción={nombre_canción, género, duración}

Contenido={**id_playlist**, nombre_canción}

Artista={**nombre**, nombre_canción}