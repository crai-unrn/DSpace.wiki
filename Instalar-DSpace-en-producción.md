> **[!] IMPORTANTE [!]**: página en construcción

## Índice
- [Configuración del usuario y home de DSpace](#Configuración-del-usuario-y-home-de-dspace)
- [Configuración de la Base de Datos](#configuración-de-la-base-de-datos)
    - [Exportar e importar dump de base de datos](#exportar-e-importar-dump-de-base-de-datos)
- [Configuración del repositorio Git](#configuración-del-repositorio-git)
    - [Clonar el repositorio del RID](#clonar-el-repositorio-del-rid)
    - [Compilar el proyecto](#compilar-el-proyecto)
    - [Automatizar el proceso de compilación](#automatizar-el-proceso-de-compilación)
- [Configuración de Tomcat](#configuración-de-tomcat)
    - [Deploy de las aplicaciones web de DSpace](#deploy-de-las-aplicaciones-web-de-dspace)
        - [Técnica A](#técnica-a)
        - [Técnica B](#técnica-b)
- [Configuración de Apache Server (proxy reverso)](#configuración-de-apache-server)
    - [Instalar Apache](#instalar-apache)
    - [Configurar Apache](#configurar-apache)
    - [Configurar SOLR para que sea accesible desde Apache](#configurar-solr-para-que-sea-accesible-desde-apache)
    - [Configuración del contexto ROOT](#configuración-del-contexto-root)
    - [Activar módulo DEFLATE](#activar-módulo-deflate)

## Configuración del usuario y home de DSpace
### Instalar dependencias de desarrollo

```bash
apt-get update && apt-get upgrade
apt-get install openjdk-8-jdk
apt-get install maven ant git
```

> **(!) Atención (!)**: Asegúrese de instalar el JDK y no solo el JRE. En este momento, DSpace requiere que se instale el JDK completo (Java Development Kit), en lugar de solo el JRE (Java Runtime Environment). Ver más en <https://wiki.lyrasis.org/display/DSDOC6x/Installing+DSpace#InstallingDSpace-JavaJDK7or8(OpenJDKorOracleJDK)>

> Nota: Puede ser que el SO instale JDK 11También puede instalar las [librerías de forma manual](https://github.com/crai-unrn/DSpace/wiki/Instalar-librerias-manualmente#apache-ant)

### Crear usuario DSpace
```bash
mkdir /var/dspace
useradd --home-dir /var/dspace dspace
chown dspace.dspace /var/dspace -R
```

> Nota: agregar `--shell /bin/bash` para que el usuario accede por bash.

## Configuración de la Base de Datos
### Lado del servidor
Para configurar el servidor de la base de datos que utilizará DSpace ver [Configuración de la Base de Datos de DSpace](https://github.com/crai-unrn/DSpace/wiki/Configuraci%C3%B3n-de-la-Base-de-Datos-de-DSpace)

### Lado del código de DSpace
Por defecto, DSpace utiliza PostgreSQL como base de datos. Sin embargo, hay que verificar que en el archivo `dspace.cfg` la configuración del db.driver y db.dialect sea igual a la siguiente:

```bash
# JDBC Driver
#    * For Postgres: org.postgresql.Driver
#    * For Oracle:   oracle.jdbc.OracleDriver
db.driver = org.postgresql.Driver

# Database Dialect (for Hibernate)
#    * For Postgres: org.dspace.storage.rdbms.hibernate.postgres.DSpacePostgreSQL82Dialect
#    * For Oracle:   org.hibernate.dialect.Oracle10gDialect
db.dialect = org.dspace.storage.rdbms.hibernate.postgres.DSpacePostgreSQL82Dialect
```

Esta configuración es utilizada por [Hibernate](http://hibernate.org/) para saber qué dialecto utilizará para comunicarse con la base de la datos.

### Exportar e importar dump de base de datos
Si se desea exportar una base de datos, ya sea para generar una copia de respaldo (backup) como para importar en otro servidor, es posible utilizar la herramienta `pg_dump` de Postgres, la cual vuelca una base de datos como una secuencia de instrucciones SQL en formato de texto plano (al igual que la herramienta `mysqldump` de MySQL)

#### Opción 1: básica
**Para exportar:**
```bash
pg_dump -h [host] -U [username] [dbname]> [path to dump]/dumpfile.sql
```
Ejemplo:
```bash
pg_dump -U dspace dspace -O -x > dspace-2019-04-05.sql
```

**Para importar:***
```bash
psql -U [username] -W [dbname] < [path to dump]/dumpfile.sql
```
Ejemplo:
```bash
psql -U dspace -W dspace < dspace-2019-04-05.sql
```

#### Opción 2: moderada
**Para exportar:**

```bash
pg_dump -h [host] -U [username] -a -b -x -O -f dumpfile.tar -F t [dbname]
# Pasar el dump a SQL, para que sirva en cualquier versión de PostgreSQL
pg_restore -F t -O -d [dumpfile.sql] [dumpfile.tar]
```

Opciones:
- `-a` o `--data-only`: Hacer dump de solo datos, no el esquema (definiciones de datos). Es decir, los datos de la tabla, los objetos grandes y los valores de secuencia.
- `-b` o `--blobs`: Incluye objetos de gran tamaño. Tenga en cuenta que los blobs se consideran datos y, por lo tanto, se incluirán cuando se use --data-only, pero no cuando se use --schema-only.
- `-x` o `--no-privileges` o `--no-acl`: Evitar el dumping de privilegios de acceso (comando grant/revoke).
- `-O` o `--no-owner`: No envía comandos para establecer la propiedad de los objetos para que coincidan con la base de datos original. Por defecto, `pg_dump` emite sentencias ALTER OWNER o SET SESSION AUTHORIZATION para establecer la propiedad de los objetos de base de datos creados. Estas declaraciones fallarán cuando se ejecute el script a menos que sea iniciado por un superusuario (o el mismo usuario que posee todos los objetos en el script). Para crear un script que pueda ser restaurado por cualquier usuario, pero que le otorgue a ese usuario la propiedad de todos los objetos, especifique -O. Esta opción solo es significativa para el formato de texto sin formato. Para los formatos de archivo, puede especificar la opción cuando llame a `pg_restore`.
- `-f [file]` o `--file=[file]`: Envía la salida a un archivo específico
- `-F [format]` o `--format=[format]`: Selecciona el formato de salida.

> Nota: ver más acerca del comando `pg_dump` en <https://www.postgresql.org/docs/9.4/app-pgdump.html> y `pg_restore` en <https://www.postgresql.org/docs/9.4/app-pgrestore.html>

Ejemplo:

```bash
pg_dump -h localhost -U dspace -a -b -x -O -f dumpfile.tar -F t dspace
```

**Para importar (o restaurar):**

```bash
dropdb [dbname]
createdb [dbname]
psql -h [host] -U [username] -d [dbname] -f dumpfile.sql
```

Ejemplo:

```bash
dropdb dspace
createdb dspace
psql -h localhost -U dspace -d dspace -f dumpfile.sql
```

## Configuración del repositorio Git
Todas las configuraciones de este apartado deberán realizarse con el usuario [dspace], creado en el apartado [Configuración del usuario y home de DSpace](#Configuración-del-usuario-y-home-de-dspace)

### Clonar el repositorio del RID
[Git](https://git-scm.com/) es un software de control de versiones diseñado por Linus Torvalds, pensando en la eficiencia y la confiabilidad del mantenimiento de versiones de aplicaciones cuando éstas tienen un gran número de archivos de código fuente. Su propósito es llevar registro de los cambios en archivos de computadora y coordinar el trabajo que varias personas realizan sobre archivos compartidos. Ver más en <https://es.wikipedia.org/wiki/Git>

```bash
cd /var/dspace
git clone https://github.com/crai-unrn/DSpace.git source
```
Esto instalará el código de DSpace del RID-UNRN en la carpeta `/var/dspace/source`

### Compilar el proyecto
[Apache Maven](https://maven.apache.org/) es una herramienta de software para la gestión y construcción de proyectos Java creada por Jason van Zyl, de Sonatype, en 2002. Es similar en funcionalidad a Apache Ant (y en menor medida a PEAR de PHP y CPAN de Perl), pero tiene un modelo de configuración de construcción más simple, basado en un formato XML. Ver más en <https://es.wikipedia.org/wiki/Maven> 

```bash
cd /var/dspace/source
mvn clean package
```

### Automatizar el proceso de compilación
[Apache Ant](https://ant.apache.org/) es una herramienta usada en programación para la realización de tareas mecánicas y repetitivas, normalmente durante la fase de compilación y construcción (build). Es, por tanto, un software para procesos de automatización de compilación, desarrollado en lenguaje Java que tiene la ventaja de no depender de las órdenes del shell de cada sistema operativo, sino que se basa en archivos de configuración XML y clases Java para la realización de las distintas tareas, siendo idónea como solución multi-plataforma. Ver más en <https://es.wikipedia.org/wiki/Apache_Ant>

```bash
cd /var/dspace/source/dspace/target/dspace-installer
ant fresh_install
```

## Configuración de Tomcat
Para instalar y configurar Apache Tocamt leer la documentación [Configuración de Tomcat para DSpace](https://github.com/crai-unrn/DSpace/wiki/Configuraci%C3%B3n-de-Tomcat-para-DSpace)

### Deploy de las aplicaciones web de DSpace
Existen dos tecnicas u opciones para que tomcat encuentre las aplicaciones web de nuestro DSpace:

#### Técnica A
Indicar la instalación de la aplicación web a Tomcat mediante un archivo XML alojado en `[tomcat]/conf/Catalina/localhost`. Por ejemplo:

```sh
nano /etc/tomcat8/conf/Catalina/localhost/jspui.xml
```

```xml
# Define un contexto para la interfaz JSPUI de DSpace
<?xml version='1.0'?>
<Context
  docBase="[dspace]/webapps/jspui"
  reloadable="true"
  cachingAllowed="false"
/>
```
De la misma forma, podemos crear contextos adicionales para las demás aplicaciones web de DSpace. Tener en cuenta que, por lo mínimo, deberemos crear contextos para JSPUI y/o XMLUI, SOLR y OAI.

> **Aclaración**: El nombre del archivo (sin incluir el sufijo "_.xml_") será el nombre del contexto Por ejemplo, `jspui.xml` define el contexto en `http://host:8080/jspui`

Para definir un contexto raíz utilizando esta técnica:
```sh
nano /etc/tomcat8/conf/Catalina/localhost/ROOT.xml
```
```xml
# Define un contexto RAÍZ para la interfaz JSPUI de DSpace
<?xml version='1.0'?>
<Context
  docBase="[dspace]/webapps/jspui"
  reloadable="true"
  cachingAllowed="false"
/>
```
De esta forma, `ROOT.xml` define el contexto en `http://host:8080`, dejando más limpia la url de nuestro repositorio.

> La configuración de contexto de Tomcat anterior muestra la adición de lo siguiente a cada elemento <Context>:
`reloadable="true"` y `cachingAllowed="false"`. Esta configuración es extremadamente útil cuando recién comienza a utilizar DSpace, ya que le permite modificar el DSpace XMLUI (XSLTs o CSS) o JSPUI (JSPs) y ver cómo Tomcat recarga sus cambios automáticamente (sin tener que reiniciar el servicio). Sin embargo, vale la pena señalar que la documentación de Apache Tomcat recomienda que los sitios de producción dejen los valores predeterminados en su lugar (`reloadable = "false"` y `cachingAllowed = "true"`), ya que permitir que Tomcat recargue automáticamente todos los cambios puede generar una "sobrecarga de tiempo de ejecución significativa".

#### Técnica B
Es una técnica simple y completa que permite a Tomcat, mediante enlaces simbólicos, conocer el directorio en todo momento de las aplicaciones web de DSpace.

```sh
ln -s [dspace]/webapps/jspui [tomcat]/webapps/jspui
ln -s [dspace]/webapps/solr [tomcat]/webapps/solr
ln -s [dspace]/webapps/oai [tomcat]/webapps/oai
```
De igual manera, podemos asignar un contexto ROOT, llamando al directorio de esa misma forma. Ejemplo:
```sh
ln -s [dspace]/webapps/jspui [tomcat]/webapps/ROOT
```

## Configuración de Apache Server
En un servidor de producción para aplicaciones DSpace, generalmente se utiliza un Apache Web Server como punto de entrada a DSpace. En este caso podemos configurar Apache Web como un **proxy reverso o inverso** para ocultar los servidores que contienen realmente las aplicaciones web. En este enfoque, DSpace es levantado por un Web Container, como por ejemplo Apache Tomcat, y todas las solicitudes hacia Tomcat son manejadas primero por Apache Web Server y luego son pasadas a Tomcat.

### Instalar Apache
```sh
apt-get install apache2
```

### Configurar Apache
Seguir atentamente los pasos de la guía [Configurar Apache Server](https://github.com/crai-unrn/DSpace/wiki/Configurar-Apache-Server)

### Configurar SOLR para que sea accesible desde Apache
> **(!) Atención (!)**: tener en cuenta que hay que restringir el acceso a la ruta hacia SOLR (por ejemplo `/solr`) desde la configuración del proxy reverso (p.e. desde Apache HTTPD).

Agregar al archivo [vhost de Apache](https://github.com/crai-unrn/DSpace/wiki/Configurar-Apache-Server#crear-archivo-vhost-de-dspace) lo siguiente:
```xml
<VirtualHost *:80>

  { ...configuraciones previas...}

  # Se bloquea el acceso de solr desde afuera
  <Location /solr>
    Order Deny,Allow
    Deny from all
    Allow from 10. 127.0
  </Location>
</VirtualHost>
```

### Configuración del contexto ROOT
Si en el apartado [Deploy de las aplicaciones web de DSpace](#deploy-de-las-aplicaciones-web-de-dspace) se define el contexto como ROOT (sea cuál sea la técnica utilizada), se deberá cambiar del archivo [vhost de Apache](https://github.com/crai-unrn/DSpace/wiki/Configurar-Apache-Server#crear-archivo-vhost-de-dspace) la siguiente sección:

```bash
  RewriteEngine On
  RewriteRule ^/$ http://%{SERVER_NAME}/jspui [R] 
```

Por algo parecido a esto:

```bash
  # R: enviar una redirección HTTP al navegador
  # NC: no distinguir entre mayúsculas y minúsculas
  # L: si la regla coincide, no se procesarán más reglas
  RewriteEngine On
  RewriteRule (.*)/jspui/(.*) $1/$2 [R,L,NC]
```

### Activar módulo DEFLATE
El módulo `mod_deflate` del servidor web Apache permite la compresión de archivos HTML y CSS mediante gzip.
De esta forma se puede llegar a reducir el volumen de los datos que vayan a ser transferidos hasta un 70 %. Esto se refleja en tiempos de carga más breves para el sitio web. Dicha compresión puede mejorar notablemente el rendimiento, sobre todo en el caso de aquellos usuarios con conexiones más lentas (por ejemplo a través de un Smartphone).

```xml
<VirtualHost *:80>

  { ...configuraciones previas...}
  
  #Se comprime todos los contenidos textuales
  <IfModule mod_deflate.c>
    AddType text/javascript .js
    AddOutputFilterByType DEFLATE text/html text/plain text/xml text/css
    AddOutputFilterByType DEFLATE text/javascript application/x-javascript application/javascript application/ecmascript
    AddOutputFilterByType DEFLATE application/xml application/xhtml+xml application/json
    AddOutputFilterByType DEFLATE application/rss+xml application/atom+xml  
    AddOutputFilterByType DEFLATE application/vnd.ms-fontobject application/x-font-ttf font/opentype image/svg+xml
  </IfModule>
</VirtualHost>
```