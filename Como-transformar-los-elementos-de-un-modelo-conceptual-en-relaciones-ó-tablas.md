Una vez ha sido construido el modelo conceptual se tienen los elementos necesarios para empezar con la transformación del mismo hacia las tablas SQL. Dicha transformación puede ser descrita por los tres tipos de tablas que esta produce (la ilustración de cada situación se hará basada en el modelo conceptual construido previamente usando SQL):

![Modelo ER](https://github.com/SanchezFelipe01/modewiki/blob/master/Resources/modeloER.jpg)

1. Tabla SQL con la misma información de contenido que la entidad original de la cual se deriva: este tipo de transformación ocurre en entidades con relaciones binarias, relaciones binarias recursivas y relaciones n-arias de todas las cardinalidades.

2. Tabla SQL con la llave foránea insertada de la entidad padre: este tipo de transformación ocurre en entidades con relaciones binarias, relaciones binarias recursivas y relaciones n-arias de todas las cardinalidades. La llave foránea de una tabla referencia la llave primaria de la otra tabla con la cual se relaciona.

3. Tabla SQL derivada de una relación con todas las llaves foráneas de todas las entidades en la relación: este tipo de transformación ocurre en relaciones binarias, binarias recursivas y relaciones n-arias con cardinalidad "muchos a muchos". 

### Relación binaria

`CREATE TABLE cuenta (
    `usuario     VARCHAR2(30 CHAR) NOT NULL,`
    `contraseña  VARCHAR2(30 CHAR) NOT NULL,`
    `tipo        VARCHAR2(30 CHAR) NOT NULL,`
    `id          CHAR(4 CHAR) NOT NULL`
);`

`ALTER TABLE cuenta ADD CONSTRAINT pk_cuenta PRIMARY KEY ( usuario );`

`CREATE TABLE playlist (
    id      CHAR(4 CHAR) NOT NULL,
    nombre  VARCHAR2(30 CHAR) NOT NULL
);`

`ALTER TABLE playlist ADD CONSTRAINT pk_playlist PRIMARY KEY ( id );`

`ALTER TABLE cuenta`
    `ADD CONSTRAINT "fk_cuenta_playlist" FOREIGN KEY ( id )`
        `REFERENCES playlist ( id );`

### Relación binaria recursiva

CREATE TABLE persona (
    email          VARCHAR2(50 CHAR) NOT NULL,
    nombre         VARCHAR2(50 CHAR) NOT NULL,
    email_seguido  VARCHAR2(50 CHAR) NOT NULL
);

ALTER TABLE persona ADD CONSTRAINT pk_persona PRIMARY KEY ( email );

ALTER TABLE persona
    ADD CONSTRAINT fk_persona_persona FOREIGN KEY ( email_seguido )
        REFERENCES persona ( email );

### Relación n-aria (ternaria)

CREATE TABLE persona (
    email   VARCHAR2(50 CHAR) NOT NULL,
    nombre  VARCHAR2(50 CHAR) NOT NULL
);

ALTER TABLE persona ADD CONSTRAINT pk_persona PRIMARY KEY ( email );

CREATE TABLE dispositivo (
    tipo            VARCHAR2(50 CHAR) NOT NULL,
);

CREATE TABLE cuenta (
    usuario     VARCHAR2(30 CHAR) NOT NULL,
    contraseña  VARCHAR2(30 CHAR) NOT NULL,
    tipo        VARCHAR2(30 CHAR) NOT NULL
);

ALTER TABLE cuenta ADD CONSTRAINT pk_cuenta PRIMARY KEY ( usuario );

CREATE TABLE vinculacion (
    email                       VARCHAR2(50 CHAR) NOT NULL,
    usuario                     VARCHAR2(30 CHAR) NOT NULL,
    tipo                        VARCHAR2(50 CHAR) NOT NULL,
);

ALTER TABLE vinculacion
    ADD CONSTRAINT fk_vinculacion_dispositivo FOREIGN KEY ( tipo )
        REFERENCES dispositivo ( tipo );

ALTER TABLE vinculacion
    ADD CONSTRAINT fk_vinculacion_persona FOREIGN KEY ( email )
        REFERENCES persona ( email );

ALTER TABLE vinculacion
    ADD CONSTRAINT fk_vinculacion_cuenta FOREIGN KEY ( usuario )
        REFERENCES cuenta ( usuario );

# Relacion binaria con cardinalidad "muchos a muchos" (M:N) 

CREATE TABLE playlist (
    id      CHAR(4 CHAR) NOT NULL,
    nombre  VARCHAR2(30 CHAR) NOT NULL
);

ALTER TABLE playlist ADD CONSTRAINT pk_playlist PRIMARY KEY ( id );

CREATE TABLE cancion (
    nombre    VARCHAR2(30 CHAR) NOT NULL,
    género    VARCHAR2(15 CHAR) NOT NULL,
    duración  NUMBER(4) NOT NULL,
);

CREATE TABLE playlistcancion (
    playlist_id CHAR(4 CHAR) NOT NULL
    nombre VARCHAR2(30 CHAR) 
);

ALTER TABLE playlistcancion ADD CONSTRAINT pk_playlist PRIMARY KEY ( id );
ALTER TABLE playlistcancion 
     ADD CONSTRAINT fk_playlist_cancion FOREIGN KEY (id)
        REFERENCES playlist (id);
ALTER TABLE playlistcancion 
     ADD CONSTRAINT fk_cancion_playlist FOREIGN KEY (nombre)
        REFERENCES cancion (nombre);

Puede consultar más acerca de cada patrón exacto de transformación para todas las posibilidades [aquí](https://drive.google.com/open?id=1JtdDRpGrvcCESjbtGSnQFjiMzk4k5nPZ)