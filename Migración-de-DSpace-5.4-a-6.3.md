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

El antiguo archivo **build.properties** ya no se usa ni se admite:
* Como parte de la adición de este nuevo esquema de configuración, muchos de los ajustes de configuración en DSpace (principalmente aquellos en módulos `/*.cfg`) tuvieron que ser renombrados o antepuestos con el nombre del módulo. _**Esto significa que ya no se garantiza que las configuraciones 5.x (o inferiores) sean compatibles con 6.x**_. Si es posible, es recomendable comenzar con configuraciones nuevas y mover todas las configuraciones personalizadas localmente al nuevo archivo **local.cfg**.
* Los Usuarios de Tareas de Curación deben tener en cuenta que, los cambios en el soporte de configuración de DSpace, han cambiado significativamente la forma en que funcionan las Propiedades de tareas. Consultar la siguiente documentación para obtener más detalles del Sistema de Curación <https://wiki.duraspace.org/display/DSDOC6x/Curation+System>

### Cita en PDF
Se cambió el nombre del archivo de configuración de la página de portada de citas PDF (de _diffminate-citation.cfg_ a _citation-page.cfg_). Consulte la siguiente documentación para obtener más detalles <https://wiki.duraspace.org/display/DSDOC5x/PDF+Citation+Cover+Page>

### Eliminación de Legacy Search Engine y Legay Browse System
El motor de búsqueda heredado (basado en Apache Lucene, API de código abierto para recuperación de información) y el sistema de navegación heredado (basado en tablas de base de datos) se han eliminado a partir de la versión de DSpace 6.0. Por otro lado, DSpace ahora solo usa Discovery (basado en Apache Solr) para todas las capacidades de Búsqueda y/o Navegación.

### Eliminación de Lightweight Networking Interface (LNI)
Lightweight Networking Interface o _Interfaz de Red Ligera de DSpace (LNI)_, que admite la API WebDAV / SOAP / RPC, se ha eliminado a partir de la versión de DSpace 6.0.
DuraDSpace recomienda usar REST ó SWORD (v1 o v2) como reemplazo. Sin embargo, si aún se necesita, LNI (sin mantenimiento) todavía está disponible en <https://github.com/DSpace/dspace-lni>. Para información más detallada de LNI, ver <https://wiki.duraspace.org/display/DSPACE/LightweightNetworkInterface>

### Eliminación del soporte con SRB
La compatibilidad con el almacenamiento de archivos SRB (**Storage Resource Broker**) se ha eliminado a partir de la versión de DSpace 6.0. Cómo reemplazo, se agregó un nuevo sistema que presenta una opción de almacenamiento de archivos local tradicional (predeterminada) y una opción de almacenamiento de archivos de Amazon S3 (consultar la documentación de la capa de almacenamiento, especialmente [Configuración de Bitstream Store](https://wiki.duraspace.org/display/DSDOC6x/Storage+Layer#StorageLayer-ConfiguringtheBitstreamStore)). Para obtener más información sobre la eliminación de la compatibilidad con SRB, consultar también [DS-3055](https://jira.duraspace.org/browse/DS-3055).
En resumen, la compatibilidad con SRB no contaba con mantenimiento (y aparentemente no se usaba) durante muchos años, y se eliminó junto con sus configuraciones.

### Grupos de usuarios
Los grupos de usuarios **Administrador** y **Anónimo** no se pueden renombrar ni eliminar. Si alguno fuese modificado, se volverá a cambiar de nombre durante la actualización. DSpace depende de estos nombres específicos debido a cambios internos del sistema.

### Generación de miniaturas
Se ha eliminado la generación de miniaturas PDF de XPDF. Utilizar generadores cómo [ImageMagick](https://wiki.duraspace.org/display/DSDOC6x/ImageMagick+Media+Filters) o PDFBox.

### Creación de handles
La estrategia predeterminada para crear nuevos identificadores para elementos versionados ha cambiado. Ver más información en [Identifier Service Override](https://wiki.duraspace.org/display/DSDOC6x/Item+Level+Versioning#ItemLevelVersioning-IdentifierServiceOverride)

### Estadísticas de uso de Elasticsearch
La función de estadísticas de uso de Elasticsearch está en desuso en la versión 6.0. Si bien todavía funciona, y puede continuar usándose, en una futura versión de DSpace se eliminará. Se recomienda utilizar el motor de estadísticas de SOLR predeterminado y/o la integración de DSpace con Google Analytics. Consulte [DS-2897](https://jira.duraspace.org/browse/DS-2897) para más información.

## Pasos para migrar a DSpace 6.3
A continuación se detallan una estimación de pasos que deberían seguirse a la hora de migrar DSpace a la versión 6.3. A medida que se avance con este proceso, se irá documentando el mismo con el objetivo de ayudar a la comunidad Universitaria. La documentación generada deberá publicarse libremente en la wiki del repositorio del RID-UNRN: <https://github.com/crai-unrn/DSpace/wiki>

### 1. Realizar un Backup de nuestro DSpace
Antes de comenzar la actualización, se recomienda crear una copia de seguridad de la instancia de DSpace. Las copias de seguridad son fáciles de recuperar, pero una instalación y/o actualización fallida es muy difícil. Las cosas específicas de DSpace para respaldar son: 
* Configuraciones
* Modificaciones del código fuente
* Base de datos y almacén de activos.
* En el servidor que ejecuta DSpace, verificar tareas cron programadas, el contenedor de servlets y la base de datos.

Realizar una copia de seguridad completa del sistema que incluya:
* Base de datos: realizar un snapshot a través del comando `pg_dump` de Postgres.
* Assetstore: Realizar una copia de seguridad del directorio `[dspace]/assetstore`, así como su configuración `[dspace]/config/dspace.cfg` ("_assetstore.dir_" y "_assetstore.dir.#_")
* Personalizaciones: si se posee un código personalizado, como temas, modificaciones y/o scripts, realizar una copia de los mismos.
* Datos estadísticos: Realizar una copia de seguridad de los directorios:
  * `[dspace]/elasticsearch`
  * `[dspace]/solr/statistics`

### 2. Actualizar los requisitos del servidor
Como se mencionó anteriormente, DSpace 6.3 cuenta con requisitos mínimos de sistema. Ver sección [Requisitos mínimos para migrar a DSpace 6.3](#requisitos-mínimos-para-migrar-a-dspace-6.3).