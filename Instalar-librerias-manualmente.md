A veces es necesario instalar dependencias manualmente, ya sea porque genera conflicto, estan deprecadas o porque el Sistema Operativo ya no contiene los paquetes para instalarlas.

## Índice
- [Java Development Kit 8](#jdk-8)
- [Apache Maven](#apache-maven)
- [Apache Ant](#apache-ant)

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

### Apache Maven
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

    y agregar lo siguiente
    ```bash
    # Siguiendo el ejemplo anterior de JDK 8
    export JAVA_HOME=/usr/lib/jvm/[java_version]
    export M2_HOME=/usr/local/maven
    export MAVEN_HOME=/usr/local/maven
    export PATH=${M2_HOME}/bin:${PATH}
    ```

    Por último, cargar las variables de entorno (deberá hacerse para cada usuario del sistema)
    ```bash
    source /etc/profile.d/maven.sh
    ```

5. Verificar

    ```bash
    mvn -version
    ```

Fuente: <https://linuxize.com/post/how-to-install-apache-maven-on-ubuntu-18-04/>

Download Maven: <http://maven.apache.org/download.cgi>

### Apache Ant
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

    y agregar lo siguiente
    ```bash
    export ANT_HOME=/usr/local/ant
    export PATH=${ANT_HOME}/bin:${PATH}
    ```

    Por último, cargar las variables de entorno (deberá hacerse para cada usuario del sistema)
    ```bash
    source /etc/profile.d/ant.sh
    ```

5. Verificar

    ```bash
    ant -version
    ```

Fuente: <https://medium.com/@girishkr/install-apache-ant-1-10-on-ubuntu-16-04-7e249765e1bc>

Download Ant: <https://ant.apache.org/bindownload.cgi>