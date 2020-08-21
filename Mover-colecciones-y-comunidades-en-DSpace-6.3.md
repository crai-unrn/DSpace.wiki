## Índice
- [Recomendaciones](#recomendaciones)
- [Mover colección de una comunidad a otra](#Mover-colección-de-una-comunidad-a-otra)
- [Mover una subcomunidad de comunidad a otra](#Mover-una-subcomunidad-de-comunidad-a-otra)
- [Transformar una subcomunidad a comunidad principal](#Transformar-una-subcomunidad-a-comunidad-principal)

## Recomendaciones
- Hacer un backup de la base de datos antes de realizar cualquier acción
- Utilizar el usuario `postgres` del sistema donde esta alojado el repositorio
- Reparar los índices de DSpace una vez terminada la operación (opcional)
- Ver el script <https://gist.github.com/alanorth/392c4660e8b022d99dfa>

## Mover colección de una comunidad a otra
Existen dos vías para realizar esta acción. La primera consiste en crear una colección en la comunidad destino, mover sus items e eliminar la colección vieja. Este paso se puede realizar a través de la UI de DSpace. Sin embargo, es tedioso y lento de hacer.
Como segunda opción, podemos manipular la base de datos de DSpace y cambiar a nuestra voluntad las colecciones. Por alguna razón, al realizar esta opción, la colección cambiará de ID y de Handle.
Será necesario re-indexar los ítems ya que al mover una subcomunidad y/o colección, la comunidad padre sigue contando los archivos que no posee. Es posible que se deba borrar la caché de Cocoon para actualizar los senderos de ruta de navegación.

### Paso 0: iniciar sesión con el usuario postgres

```sh
sudo su postgres
psql [database_name]
```

> Cambiar `[database_name]` por el nombre de la base de datos de DSpace alojada en el servidor.

### Paso 1: buscar los IDs
Para buscar los ids de la colección y las comunidades afectadas (oringen y destino), debemos realizar una consulta a la tabla **handle** de la base de datos de DSpace que estemos utilizando.

```sql
--Esta consulta obtiene el id del recurso (ítem, comunidad o coleccion) a través de un handle
select * from handle where handle = $HANDLE;
```

> Cambiar la variable `$HANDLE` por el handle de la colección o comunidad a buscar. El handle se escribe entre comillas simples.

### Paso 2: Comprobar los IDs
A modo informativo:
1. COLECCTION_ID: id de la colección a mover
2. COMMUNITY_ORIGIN_ID: id de la comunidad que contiene actualmente a la colección
3. COMMUNITY_DESTINY_ID: id de la nueva comunidad a donde se alojará la colección

Para comprobar la información se revisará la tabla **community2collection**

```sql
SELECT *
FROM community2collection
WHERE community_id = COMMUNITY_ORIGIN_ID AND collection_id = COLECCTION_ID;
```

### Paso 3: Mover la colección

```sql
UPDATE community2collection
SET community_id = COMMUNITY_DESTINY_ID
WHERE collection_id = COLECCTION_ID and community_id = COMMUNITY_ORIGIN_ID;
```

> **[!] Importante [!]**: Al realizar este paso, tanto el handle como el ID de la colección cambiarán

## Mover una subcomunidad de comunidad a otra
TODO

## Transformar una subcomunidad a comunidad principal
A veces es necesario convertir una subcomunidad en una comunidad principal dentro de DSpace.

### Paso 0: iniciar sesión con el usuario postgres

```sh
sudo su postgres
psql [database_name]
```

> Cambiar `[database_name]` por el nombre de la base de datos de DSpace alojada en el servidor.

### Paso 1: buscar los IDs
Para buscar el id dela subcomunidad a mover debemos realizar una consulta a la tabla **handle** de la base de datos de DSpace que estemos utilizando.

```sql
--Esta consulta obtiene el id del recurso (ítem, comunidad o coleccion) a través de un handle
select * from handle where handle = $HANDLE;
```

> Cambiar la variable `$HANDLE` por el handle de la colección o comunidad a buscar. El handle se escribe entre comillas simples.

### Paso 2: Comprobar conexiones entre comunidades

Para comprobar la información se revisará la tabla **community2collection**. Esta tabla contiene las relaciones entre las comunidades. Es decir, es posible saber si una comunidad es padre o hija de otra comunidad. Las comunidades principales no tienen padres, es decir son huerfanas, y no aparecen nunca como `child_comm_id` dentro de esta tabla.

Si una comunidad no aparece en esta tabla significa que es una comunidad principal y que no cuenta con subcomunidades. Por otro lado, puede tener colecciones y dichas relaciones aparece en la tabla `community2collection` 

```sql
SELECT *
FROM community2community
WHERE child_comm_id = COMMUNITY_ID;
```

> Una comunidad sólo puede tener un padre. Si no tiene padre no debería aparecer en la lista. Reemplazamos el COMMUNITY_ID por el ID de la subcomunidad a convertir.

### Paso 3: Eliminar la relación de parentezco

Sí la comunidad a transformar tiene un padre, deberemos eliminar dicha relación

```sql
DELETE FROM community2community
WHERE child_comm_id = COMMUNITY_ID;
```

Al mover o transformar una comunidad a principal debemos saber que todas las subcomunidades y colecciones dentro tambien se moverán. Esto significa que no tendremos que moverlas una por una.