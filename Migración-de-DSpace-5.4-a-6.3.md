> IMPORTANTE: El SEDICI de la Universidad Nacional de la Plata aconseja utilizar la versión 6.3 de DSpace en lugar de la 6.0, ya que, a esta última, la consideran muy vieja y con muchísimos problemas de funcionamiento y, quizás, algunos de seguridad.

***
## Para tener en cuenta
### Actualización de la estructura de base de datos automatizada
Las migraciones de datos ahora están AUTOMATIZADAS (usando FlywayDB). Esto significa que no se necesita ejecutar manualmente scripts SQL. En cambio, la primera vez que ejecute DSpace, actualizará automáticamente la estructura de su base de datos (según sea necesario) y migrará todos sus datos para que sean compatibles con la versión instalada de DSpace.
> Flyway es una herramienta de migración de base de datos de código abierto. Favorece fuertemente la simplicidad y la convención sobre la configuración. Se basa en solo 7 comandos básicos: Migrar, Limpiar, Información, Validar, Deshacer, Línea base y Reparar. https://flywaydb.org/

### Re-indexar automáticamente todo el contenido
Si la estructura de la base de datos se actualiza, el proceso de migración activará una re-indexación de todo su contenido después de la implementación en Tomcat.

### Probar el proceso de actualización
Para minimizar el tiempo de inactividad, siempre se recomienda realizar primero una actualización de DSpace utilizando un servidor de desarrollo o prueba. Se deberá tener en cuenta los problemas encontrados (y sus soluciones) antes de intentar actualizar el servidor de producción. 
La práctica hace la perfección y minimiza los problemas y  tiempo de inactividad. Además, si se está utilizando un sistema de control de versiones, como subversion o git, para administrar sus características o modificaciones desarrolladas localmente, puede realizar todas las actualizaciones en su sistema de control de versiones local en su servidor de Desarrollo y confirmar los cambios. De esa manera, su servidor de producción puede simplemente verificar su código bien probado y actualizado.

## Requisitos mínimos para migrar a DSpace 6.3
|   Requerimientos DSpace 5.4 (Actual)  |   Requerimientos DSpace 6.3   | Acción     |
|:-------------------------------------:|:-----------------------------:|------------|
| PostgreSQL 9.1.24                     | PostgreSQL 9.4 o superior     | Actualizar |
| Java 7 (OpenJDK 7u121-2.6.8-2~deb7u1) | Java 7 o 8 (OpenJDK)          |            |
| Apache Maven 3.0.4                    | Apache Maven 3.0.5 o superior | Actualizar |
| Apache Ant 1.8.2                      | Apache Ant 1.8 o superior     |            |
| Apache Tomcat 7                       | Apache Tomcat 7 o superior    |            |

## Cambios significativos de DSpace 6.3
DSpace 6.3 presenta algunos cambios significativos a tener en cuenta antes de migrar:

### Cambio del archivo buil.properties por local.cfg
El archivo de configuración **build.properties** ha sido reemplazado por un archivo de configuración denominado **local.cfg**. Este archivo permite anular fácilmente cualquier configuración, desde archivos _dspace.cfg_ o modules `/*.cfg`. Para ello, solo restaría copiar el contenido del módulo `/*.cfg` en el **local.cfg** y especificar un nuevo valor. También proporciona opciones de configuración mejoradas como se detalla en la documentación de referencia <https://wiki.duraspace.org/display/DSDOC6x/Configuration+Reference>