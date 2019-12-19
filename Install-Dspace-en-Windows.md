# Install Dspace en Windows

Fuente: https://wiki.duraspace.org/display/DSPACE/Installing+DSpace+on+Windows

#### Entorno de trabajo
1. Instalar git
2. Instalar gitKraken
3. Instalar Cmder
4. Clonar el repositorio: https://github.com/crai-unrn/DSpace
5. Instalar VsCode

#### Entorno de desarrollo
1. Instalar java JDK8u201 x64
2. Instalar Tomcat 8.5.35 (usuario y contraseña dspace)
3. Instalar postgresql 8.4.21 x86 (contraseña: admin)
    1. Descargar e instalar el driver psqlODBC (64 y 32 bits) de https://www.postgresql.org/ftp/odbc/versions/msi/
4. Descargar la versión binaria de apache Ant 1.10.5-bin y copiarla en el directorio C:
5. Descargar la version binaria de apache Maven 3.6.0-bin y copiarla en el directorio C:
6. Añadir las direcciones "C:\apache-ant-1.10.5\bin;C:\apache-maven-3.6.0\bin;C:\Program Files\Java\jdk1.8.0_201\bin;" al path de windows (variables de sistema).
7. Crear las variables
    ```sh
    ANT_HOME: "C:\apache-ant-1.10.5"
    JAVA_HOME: "C:\Program Files\Java\jdk1.8.0_201"
    ```
    en las variables del usuario. Con sus respectivas direcciones.
8. Bajar cmder

#### Base de datos
1. Iniciar pgAdmin
2. Crear un usuario dspace (contraseña: dspace) y asiganarle todos los permisos
3. Crear una base de datos dspace

#### Una vez instalado todo:
1. Iniciar cmder
2. Ir a la carpeta DSpace/dspace
3. Ejecutar el comando "mvn package"
4. Ir a la carpeta DSpace/dspace/target/dspace-installer
5. Ejecutar el comando "ant fresh_install"
6. Ir a la carpeta C:/dspace/webapps, copiar los archivos y pegarlos en la carpeta C:\Program Files\Apache Software Foundation\Tomcat\webapps
7. Ir a la carpeta C:/dspace/bin y ejecutar el comando "dspace create-administrator". Esto permitira crear un usuarios adminsitrador del sistema.