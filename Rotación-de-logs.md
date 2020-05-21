Periódicamente en el servidor es necesario hacer una rotación de los archivos de logs (o [log rotation](https://en.wikipedia.org/wiki/Log_rotation)) debido a que éstos pueden llegar a crecer excesivamente de tamaño y consumir el espacio libre disponible.

Rotar los archivos puede implicar:
* reducir el tamaño del archivo original,
* almacenar antiguas entradas de logs en distintos archivos de rotación,
* eliminar archivos de logs rotados a medida que pasa el tiempo,
* comprimir archivos de rotación, entre otras acciones.

# Logrotate
[Logrotate](https://linux.die.net/man/8/logrotate) está diseñado para facilitar la administración de sistemas que generan grandes cantidades de archivos de registro (logs). Permite la rotación automática, la compresión, la eliminación y el envío por correo de archivos de registro. A su vez, cada uno de estos archivos puede manejarse diariamente, semanalmente, mensualmente o cuando crezca demasiado.

Mediante logrotate se pueden realizar rotaciones de forma automática a partir de la validación periódica de condiciones sobre los archivos de logs y de acciones específicas de rotación. En `/etc/logrotate.conf` se encuentra la configuración general del programa y en `/etc/logrotate.d/*` están las configuraciones de revisión y rotación para cada aplicación monitoreada.

## Índice
* [Logs: Apache2](#logs-apache2)
* [Logs: Apache Tomcat](#logs-apache-tomcat)
* [Logs: DSpace](#logs-dSpace)
    * [Deshabilitar la rotación log4j](#deshabilitar-la-rotación-log4j)
    * [Configurar logrotate para DSpace](#configurar-logrotate-para-dSpace)

## Logs: Apache2
Al instalar Apache2, logrotate configura la siguiente regla de rotación que viene por defecto con Apache en `/etc/logrotate.d/apache2`

```sh
/var/log/apache2/*.log {
        daily
        missingok
        rotate 14
        compress
        delaycompress
        notifempty
        create 640 root adm
        sharedscripts
        postrotate
                if invoke-rc.d apache2 status > /dev/null 2>&1; then \
                    invoke-rc.d apache2 reload > /dev/null 2>&1; \
                fi;
        endscript
        prerotate
                if [ -d /etc/logrotate.d/httpd-prerotate ]; then \
                        run-parts /etc/logrotate.d/httpd-prerotate; \
                fi; \
        endscript
}
```

Es decir, se realiza una rotación semanal por cada archivo de log en el directorio `/var/log/apache2`; se comprime cada rotación, no se realiza la rotación si el peso del archivo es nulo, y se realiza hasta un máximo de 14 rotaciones.

Ahora, aumentamos la cantidad de rotaciones permitidas, rotando los logs por tamaño (ej 20mb) en lugar de por semana.

```sh
/var/log/apache2/*.log {
        daily
        missingok
        rotate 30
        compress
        size 20M
        delaycompress
        notifempty
        create 640 root adm
        sharedscripts
        postrotate
                if invoke-rc.d apache2 status > /dev/null 2>&1; then \
                    invoke-rc.d apache2 reload > /dev/null 2>&1; \
                fi;
        endscript
        prerotate
                if [ -d /etc/logrotate.d/httpd-prerotate ]; then \
                        run-parts /etc/logrotate.d/httpd-prerotate; \
                fi; \
        endscript
}
```

> Se agrega la linea ‘size 20M’ y se incrementa la cantidad de rotaciones a 30

## Logs: Apache Tomcat
Por defecto, logrotate configura la rotación de log de Tomcat en `/etc/logrotate.d/tomcatX` del archivo `/var/log/tomcat7/catalina.out`. Sin embargo, es necesario configurar una rotación con compresión de los archivos de logs `localhost_access_log.yyyy-mm-dd.txt`, ya que estos pueden llegar a ocupar mucho espacio.

Dependiendo donde se instale tomcat, el archivo de logrotate debería quedar de la siguiente forma:

```sh
/opt/tomcat/logs/catalina.out {
  copytruncate
  weekly
  rotate 52
  compress
  delaycompress
  missingok
  create 640 dspace adm
}

/opt/tomcat/logs/localhost*.txt
/opt/tomcat/logs/localhost.log
/opt/tomcat/logs/catalina.log
/opt/tomcat/logs/host-manager.log
/opt/tomcat/logs/manager.log {
  daily
  compress
  rotate 30
  delaycompress
  missingok
  notifempty
  create 640 dspace adm
}
```

La segunda sección del logrotate de tomcat se puede resumir en:

```sh
/opt/tomcat/logs/*.txt
/opt/tomcat/logs/*.log {
  daily
  compress
  rotate 30
  delaycompress
  missingok
  notifempty
  create 640 dspace adm
}
```

## Logs: DSpace
Los archivos de logs de DSpace pueden llegar a crecer mucho con el pasar del tiempo. DSpace cuenta con al menos los siguientes archivos de log: _dspace.log_, _checker.log_, _solr.log_, _handle-plugin.log_, entre otros. El uso y gestión de archivos de logs se configura desde el archivo `dspace/config/log4j.properties`.

DSpace cuenta con la configuración por defecto, es decir, se crea un archivo de log diario por cada archivo de log (por ejemplo: `dspace.log.2020-05-15`). Por tal motivo, es recomendable deshabilitar rotación de logs desde log4j y utilizar en su lugar logrotate como herramienta para rotación ya que es más simple y robusta. De la misma manera, hay que cambiar el nombre de los archivos de log generados a algo más genérico, por ejemplo, dspace.log ​sin la fecha, de forma que logrotate los pueda analizar sin problemas.

Al utilizar logrotate, se recomienda definir un esquema de rotación que:
* Rote frecuentemente el archivo `dspace.log`, ya que es uno de los más usados
* Descarte los logs viejos de `cocoon.log` y `handle.log`
* Resguarde la cantidad máxima posible de rotaciones de `dspace.log` ya que contiene mucha información que puede ser de interés en el futuro.

### Deshabilitar la rotación log4j
Modificar el Appender y su configuración para que log4j no rote los archivos de **Dspace**, **Checksum**, **Coocon** y **Solr**. Tambien, se puede cambiar el nombre de los archivos generados por nombres genericos.

En los archivos `dspace/config/log4j.properties`, `dspace/config/log4j-handle-plugin.properties` y `dspace/config/log4j-solr.properties` es necesario cambiar cambiar la linea

```
log4j.appender.file=org.apache.log4j.DailyRollingFileAppender
```

por la línea

```
log4j.appender.file=org.apache.log4j.FileAppender
```

y eliminar o comentar

```
#log4j.appender.file.DatePattern='.'yyyy-MM-dd
```

Además, sólo en el archivo `dspace/config/log4j-handle-plugin.properties` agregar:  

```
log4j.appender.A1.MaxFileSize=20M
log4j.appender.A1.MaxBackupIndex=5
```

Para más información ver commit [Deshabilita rotación de log4j de DSpace](https://github.com/crai-unrn/DSpace/commit/c3508c85bd1d48eb6531b0c0e80d9fb1424bd628)

### Configurar logrotate para DSpace
Crear el archivo `dspace` en `/etc/logrtotate.d/` que contenga lo siguiente:

```sh
# DSpace LogRotate configuration (copy to /etc/logrotate.d/dspace)
/var/dspace/install/log/checker.log
/var/dspace/install/log/cocoon.log
/var/dspace/install/log/solr.log
{
  missingok
  notifempty
  weekly
  size 100M
  rotate 5
  copytruncate
  compress
  delaycompress
}

/var/dspace/install/log/dspace.log {
  copytruncate
  daily
  size 100M
  rotate 9999999999999999
  
  dateext
  dateformat .%Y-%m-%d
  dateyesterday
  compress
  olddir /var/dspace/backups/old-logs
}
```