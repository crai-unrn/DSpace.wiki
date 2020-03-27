A veces es necesario instalar dependencias manualmente, ya sea porque genera conflicto, estan deprecadas o porque el Sistema Operativo ya no contiene los paquetes para instalarlas.

## Índice
- [Java Development Kit 8](#jdk-8)
- [Apache Maven](#apache-maven)
- [Apache Ant](#apache-ant)
- [Tomcat 9](#tomcat-9)

## JDK 8
Java Development Kit (JDK) es un entorno de desarrollo de software utilizado para desarrollar aplicaciones y applets de Java. Incluye el Java Runtime Environment (JRE), un intérprete/cargador (java), un compilador (javac), un archivador (jar), un generador de documentación (Javadoc) y otras herramientas necesarias en el desarrollo de Java.

[OpenJDK](https://openjdk.java.net/) es la versión libre de la plataforma de desarrollo Java bajo concepto de lenguaje orientado a objetos. En resumen OpenJDK es:
- Implementación gratuita y de código abierto de la plataforma Java, Standard Edition (Java SE)
- Repositorio de código abierto
- Binarios de OpenJDK preconstruidos mantenidos por Oracle
- Binarios de OpenJDK preconstruidos mantenidos por la comunidad de OpenJDK

Por otro lado, [AdopOpenJDK](https://adoptopenjdk.net/about.html) es un repositorio de acceso abierto de binarios de OpenJDK preconstruidos mantenidos por la comunidad (código abierto con licencia)

1. Instalar el repositorio AdoptOpenJDK

    ```bash
    wget -qO - https://adoptopenjdk.jfrog.io/adoptopenjdk/api/gpg/key/public | sudo apt-key add -
    sudo add-apt-repository --yes https://adoptopenjdk.jfrog.io/adoptopenjdk/deb/
    ```

2. Instalar Java 8

    ```bash
    apt update -y
    apt install adoptopenjdk-8-hotspot -y
    ```

3. Verificar

    ```bash
    java -version
    ```

4. Variable de entorno

    ```bash
    export JAVA_HOME=/usr/lib/jvm/[java_version]/jre/bin/java
    ```

Fuente: <https://installvirtual.com/install-java-8-on-debian-10-buster/>

AdoptOpenJDK Releases: <https://adoptopenjdk.net/releases.html>

## Apache Maven
Para esta sección se utilizó Apache Maven 3.6.3

1. Descargar Apache Maven
    ```bash
    wget https://apache.dattatec.com/maven/maven-3/3.6.3/source/apache-maven-3.6.3-src.tar.gz
   ```

2. Descomprimir el archivo
    ```bash
    sudo tar -xf apache-maven-3.6.3-src.tar.gz  -C /usr/local
    ```

3. Para tener más control sobre las versiones y actualizaciones de Maven, crearemos un enlace simbólico que apunte al directorio de instalación
    ```bash
    sudo ln -s /usr/local/apache-maven-3.6.0 /usr/local/maven
    ```

4. Variables de entorno
    Crear un nuevo archivo llamado maven.sh dentro del directorio `/etc/profile.d/`.

    ```bash
    sudo nano /etc/profile.d/maven.sh
    ```

    Agregar lo siguiente y guardar
    ```bash
    # Siguiendo el ejemplo anterior de JDK 8
    export JAVA_HOME=/usr/lib/jvm/[java_version]
    export M2_HOME=/usr/local/maven
    export MAVEN_HOME=/usr/local/maven
    export PATH=${M2_HOME}/bin:${PATH}
    ```

    Por último, cargar las variables de entorno (deberá hacerse para cada usuario del sistema)
    ```bash
    source /etc/profile
    ```

5. Verificar

    ```bash
    mvn -version
    ```

Fuente: <https://linuxize.com/post/how-to-install-apache-maven-on-ubuntu-18-04/>

Download Maven: <http://maven.apache.org/download.cgi>

## Apache Ant
Para esta sección se utilizó Apache Ant 1.10.7

1. Descargar Apache Ant
    ```bash
    wget https://apache.dattatec.com//ant/binaries/apache-ant-1.10.7-bin.tar.gz
   ```

2. Descomprimir el archivo
    ```bash
    sudo tar -xf apache-ant-1.10.7-bin.tar.gz  -C /usr/local
    ```

3. Para tener más control sobre las versiones y actualizaciones de Ant, crearemos un enlace simbólico que apunte al directorio de instalación
    ```bash
    sudo ln -s /usr/local/apache-ant-1.10.7 /usr/local/ant
    ```

4. Variables de entorno
    Crear un nuevo archivo llamado ant.sh dentro del directorio `/etc/profile.d/`.

    ```bash
    sudo nano /etc/profile.d/ant.sh
    ```

    Agregar lo siguiente y guardar
    ```bash
    export ANT_HOME=/usr/local/ant
    export PATH=${ANT_HOME}/bin:${PATH}
    ```

    Por último, cargar las variables de entorno (deberá hacerse para cada usuario del sistema)
    ```bash
    source /etc/profile
    ```

5. Verificar

    ```bash
    ant -version
    ```

Fuente: <https://medium.com/@girishkr/install-apache-ant-1-10-on-ubuntu-16-04-7e249765e1bc>

Download Ant: <https://ant.apache.org/bindownload.cgi>

## Tomcat 9
### Crear el grupo y usuario de tomcat (opcional)
   
```bash
sudo groupadd tomcat
sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat
```

> NOTA: Tambien puede correr tomcat bajo el usuario dspace, es decir, no crear el usuario y grupo de tomcat. **De aqui en adelante utlizaremos el usuario dpsace**.

### Instalar tomcat

Ir al directorio `/tmp` ya que es un buen directorio para descargar contenido
```bash
cd /tmp
```

Descargar tomcat utilizando el comando `wget`
```bash
wget https://apache.dattatec.com/tomcat/tomcat-9/v9.0.33/bin/apache-tomcat-9.0.33.tar.gz
```

Crear el directorio `/opt/tomcat` y extraer el contenido del registro descargado
```bash
sudo mkdir /opt/tomcat
sudo tar xzvf apache-tomcat-9*tar.gz -C /opt/tomcat --strip-components=1
```

### Actualizar permisos

Cambiar de directorio y otorgar al grupo **dspace** la propiedad de `/opt/tomcat`
```bash
cd /opt/tomcat
sudo chgrp -R dspace /opt/tomcat
```

A continuación, otorgar al grupo **dspace** acceso de lectura y ejecución al directorio `conf` y a todo su contenidos
```bash
sudo chmod -R g+r conf
sudo chmod g+x conf
```

Convertir al usuario **dspace** en el propietario de los directorios `webapps`, `work`, `temp` y `logs`:
```bash
sudo chown -R tomcat webapps/ work/ temp/ logs/
```

### Crear el servicio Tomcat en systemd
Crear un archivo llamado `tomcat.service` en el directorio `/etc/systemd/system`:

```bash
sudo nano /etc/systemd/system/tomcat.service
```

Pegar el siguiente contenido en el archivo de servicio. Modificar el valor de **JAVA_HOME** si es necesario para que coincida con el valor de la variable de entorne del sistema. También es posible modificar la configuración de asignación de memoria que se especifica en **CATALINA_OPTS**:

```bash
[Unit]
Description=Apache Tomcat Web Application Container
After=network.target

[Service]
Type=forking

Environment=JAVA_HOME=/usr/lib/jvm/java-1.11.0-openjdk-amd64
Environment=CATALINA_PID=/opt/tomcat/temp/tomcat.pid
Environment=CATALINA_HOME=/opt/tomcat
Environment=CATALINA_BASE=/opt/tomcat
Environment='CATALINA_OPTS=-Xms512M -Xmx1024M -server -XX:+UseParallelGC'
Environment='JAVA_OPTS=-Djava.awt.headless=true -Djava.security.egd=file:/dev/./urandom'

ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh

User=dspace
Group=dspace
UMask=0007
RestartSec=10
Restart=always

[Install]
WantedBy=multi-user.target
```

Luego, es necesario cargar el demonio systemd para que reconozca el nuevo archivo de servicio:
```bash
sudo systemctl daemon-reload
```

Iniciar el servicio de tomcat
```bash
sudo systemctl start tomcat
```

Verificar si hay errores en el servicio de tomcat
```bash
sudo systemctl status tomcat
```

La salida del comando anterior deberia verse como la siguiente
```bash
● tomcat.service - Apache Tomcat Web Application Container
   Loaded: loaded (/etc/systemd/system/tomcat.service; disabled; vendor preset: enabled)
   Active: active (running) since Thu 2019-10-24 17:18:11 UTC; 4s ago
  Process: 5962 ExecStart=/opt/tomcat/bin/startup.sh (code=exited, status=0/SUCCESS)
 Main PID: 5970 (java)
    Tasks: 44 (limit: 2377)
   Memory: 184.2M
   CGroup: /system.slice/tomcat.service
           └─5970 /usr/lib/jvm/java-1.11.0-openjdk-amd64/bin/java -Djava.util.logging.config.file=/opt/tomcat/conf/logging.properties -Djava.u

Oct 24 17:18:10 tomcat systemd[1]: Starting Apache Tomcat Web Application Container...
Oct 24 17:18:11 tomcat startup.sh[5962]: Tomcat started.
Oct 24 17:18:11 tomcat systemd[1]: Started Apache Tomcat Web Application Container.
```

Esto confirma que Tomcat esta corriendo correctamente en su servidor. También puede verificar a través de la URL `http://server_domain_or_IP:8080`

Fuente: <https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-9-on-debian-10>

Download Tomcat: <https://tomcat.apache.org/download-90.cgi>