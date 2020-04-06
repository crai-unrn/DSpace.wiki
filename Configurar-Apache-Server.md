## Servidor proxy inverso o reverso
En términos generales, un servidor proxy es una interfaz de comunicación en una red que se hace cargo de las peticiones y las transmite en calidad de representante a un ordenador de destino. En las redes corporativas se recurre a esta estructura para que los dispositivos cliente tengan un acceso controlado a Internet. El servidor configurado como proxy se presenta, en este caso, como la única posibilidad de conexión con la red pública. Se puede hablar, así, de un proxy de reenvío (forward proxy).

Un **servidor de reenvío** canaliza todas las solicitudes procedentes de la red interna y las transmite al servidor de destino en Internet con su propia dirección remitente. Las respuestas del servidor suelen llegar al proxy antes de que se repartan por los diferentes dispositivos cliente, que permanecen en el anonimato -a no ser que se trate de un proxy transparente. Para ahorrar ancho de banda y hacer que aumente la velocidad con la que se puede acceder a las páginas web, los servidores proxy se suelen programar de manera que sean capaces de almacenar el contenido más solicitado en el caché para que esté disponible directamente sin necesidad de tener que volver a preguntar al servidor.

<p align="center">
  <img height="400" src="https://user-images.githubusercontent.com/48287524/75888227-cf11fa80-5e09-11ea-8a0f-c614641c5f9b.png" alt="Forward Proxy">
</p>

Mientras que un proxy de reenvío protege los dispositivos cliente en una red de las influencias procedentes de Internet, un **proxy inverso**, por el contrario, trabaja de modo que los proteja en sentido opuesto. Uno o varios servidores web activan un servidor proxy de tales características como componente de seguridad adicional para que pueda hacerse cargo de las solicitudes procedentes de Internet y las transmita a un servidor backend en segundo plano.

<p align="center">
  <img height="400" src="https://user-images.githubusercontent.com/48287524/75888201-c91c1980-5e09-11ea-8cd6-1c59df72a4e2.png" alt="Reverse Proxy">
</p>

Como interfaz de comunicación antepuesta a la red, **un proxy inverso** puede asumir diversas funciones para lograr la seguridad del servidor backend y para optimizar el tráfico de datos.

Fuente: [ionos.es](https://www.ionos.es/digitalguide/servidores/know-how/que-es-un-servidor-proxy-inverso/)

## Apache como proxy inverso
En un servidor de producción para aplicaciones DSpace, generalmente se utiliza un Apache Web Server como punto de entrada a DSpace. En este caso podemos configurar Apache Web como un proxy reverso o inverso para ocultar los servidores que contienen realmente las aplicaciones web. En este enfoque, DSpace es levantado por un Web Container, como por ejemplo Apache Tomcat, y todas las solicitudes hacia Tomcat son manejadas primero por Apache Web Server y luego son pasadas a Tomcat.

### Activar AJP Connector de Tomcat
El **Apache JServ Protocol (AJP)** es una versión binaria optimizada del protocolo HTTP que, en su mayoría, se usa para permitir que Tomcat se comunique con un servidor web Apache, permitiendo entregar contenido estático y solicitudes de proxy para equilibrar las cargas de solicitudes de manera efectiva en toda la red.

<p align="center">
  <img height="400" src="https://user-images.githubusercontent.com/48287524/75894150-90cd0900-5e12-11ea-9abf-ac927a04f758.png" alt="Apache y tomcat">
</p>

En el archivo `/etc/tomcat8/server.xml` de Tomcat, asegurarse de que el conector AJP no esté COMENTADO. Por lo general, esto se ejecuta en el puerto 8009, pero se puede cambiar.

```xml
<!-- Define an AJP 1.3 Connector on port 8009 -->
<Connector port="8009" protocol="AJP/1.3" />
```

### Habilitar módulos de Apache
```bash
a2enmod rewrite proxy proxy_ajp
```
    
  * **rewrite**: le agrega al servidor web Apache la posibilidad de re-escribir los requerimientos de URL que recibe desde la internet. La importancia de este módulo es la posibilidad de escribir direcciones amigables (Friendly URL's)
  * **proxy**: para redirigir conexiones de Apache.
  * **proxy_ajp**: para trabajar con el protocolo AJP para Tomcat.

### Crear archivo vhost de Dspace
Crear un nuevo host virtual en el servidor HTTP Apache para representar el sitio de DSpace.

```bash
nano /etc/apache2/sites-available/dspace.conf
```
En el archivo creado, poner lo siguiente:

```xml
<VirtualHost *:80>
  ServerAdmin root@localhost
  ServerName rid.unrn.edu.ar
  # Opcional
  ServerAlias dspace.localhost

  # Deshabilita el Forward Proxy
  ProxyRequests Off

  # Redirige todas las solicitudes al puerto 8009 (Conector AJP de Tomcat)
  # Proxy hacia dspace
  ProxyPass / ajp://localhost:8009/
  ProxyPassReverse / ajp://localhost:8009/

  # Configuración de Apache HTTP Server Logging  
  LogLevel warn
  ErrorLog ${APACHE_LOG_DIR}/error-rid-unrn.log
  CustomLog ${APACHE_LOG_DIR}/access-rid-unrn.log combined
</VirtualHost>
```

> NOTA: si no funciona el conector AJP, se puede crear un `vhost` que no lo utilice. Para ello, comentar nuevamente a línea [Activar AJP Connector de Tomcat](#activar-ajp-connector-de-tomcat). Un ejemplo sería:

```xml
<VirtualHost *:80>
  ServerAdmin root@localhost
  ServerName rid.unrn.edu.ar
  # Opcional
  ServerAlias dspace.localhost

  # Deshabilita el Forward Proxy
  ProxyRequests Off

  RewriteEngine On
  RewriteRule ^/$ http://%{SERVER_NAME}/jspui [R]  

  # Deshabilita el Forward Proxy
  ProxyRequests Off

  # Preserva el header original del navegador del cliente
  # al construir la solicitud proxy para enviar al servidor de destino.
  ProxyPreserveHost On

  # ProxyPass especifica el mapeo de peticiones entrantes al servidor backend
  ProxyPass /jspui http://170.210.45.108:8080/jspui/
  ProxyPassReverse /jspui http://170.210.45.108:8080/jspui/

  ProxyPass /oai http://170.210.45.108:8080/oai/
  ProxyPassReverse /oai http://170.210.45.108:8080/oai/

  ProxyPass /solr http://170.210.45.108:8080/solr/
  ProxyPassReverse /solr http://170.210.45.108:8080/solr/

  # Configuración de Apache HTTP Server Logging  
  LogLevel warn
  ErrorLog ${APACHE_LOG_DIR}/error-rid-unrn.log
  CustomLog ${APACHE_LOG_DIR}/access-rid-unrn.log combined
</VirtualHost>
```

* Ver archivo [vhost de CICBA](https://github.com/CICBA/DSpace/blob/master/dspace/config/vhost.conf)
* Ver [documentación oficial de DSpace](https://wiki.lyrasis.org/display/DSDOC6x/Installing+DSpace#InstallingDSpace-UsingSSLonApacheHTTPDinfrontofTomcat(runningonports80and443)) sobre Apache Server

### Habilitar vhost de DSpace
```sh
a2ensite dspace.conf
```

### Reiniciar servidor Apache
```sh
service apache2 restart
```