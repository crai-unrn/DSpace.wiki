### Pasos para actualizar la versión de la UNRN de DSpace 

#### 1- Abrir la consola
```bash
ssh root@ip_del_servidor
 ```
#### 2- Cambiar de usuario (IMPORTANTE)
```bash
su dspace
bash
```
#### 3- Acceder a la carpeta de DSpace en el servidor
```bash
cd /var/dspace/source/DSpace
```
#### 4- Verificar que los archivos pertenezcan al usuario dspace
```bash
find -not -user dspace -or -not -group dspace
```
> **NOTA:** si encuentra algun archivo, se deberá hacer un chown para cambiar la propiedad de dichos archivos al usuario dspace. Esto se debe a que cuando se compila el software, se hace con un usuario distinto al de dspace.
#### 5- Actualizar repositorio
```bash
git pull origin master-unrn2
```
#### 6- En otra consola y con usuario ROOT, parar el servidor Tomcat
```bash
root$ service tomcatX stop
```
#### 7- De vuelta a la consola principal, ejecutar el compilador maven de java
Estando en la ruta: /var/dspace/source/DSpace
```bash
mvn clean package
```
#### 8- Ejecutar el compilador de paquetes ANT
```bash
cd dspace/target/dspace-installer
ant update
```
#### 9- En la consola secundaria, iniciar el servidor Tomcat
```bash
roo$: service tomcatX start
```
#### Actualizar caché de OAI
Es importante que el servidor Tomcat esté corriendo
```bash
cd /var/dspace/install/bin
./dspace oai import -c
```
> **Nota:** es altamente recomendable al actualizar los metadatos de mapeos de los registros o al crear nuevos sets OAI
#### Actualizar índices
Es importante que el servidor Tomcat esté corriendo
```bash
cd /var/dspace/install/bin
./dspace index-discovery
```
> **Nota:** es altamente recomendable al actualizar los índices de los metadatos, tales como los autores, directores, etc.