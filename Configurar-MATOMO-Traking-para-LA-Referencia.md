> **[!] Importante [!]**: leer atentamente las instrucciones de [DSpace Usage Stats Collector](https://dspace-stats-collector.readthedocs.io/en/latest/readme.html)

[La Red Federada de Repositorios Institucionales de Publicaciones Científicas](http://www.lareferencia.info/es/), o simplemente LA Referencia, es una red latinoamericana de repositorios de acceso abierto. Por medio de sus servicios, apoya las estrategias nacionales de Acceso Abierto en América Latina mediante una plataforma con estándares de interoperabilidad, compartiendo y dando visibilidad a la producción científica generada en las instituciones de educación superior y de investigación científica.

LA Referencia, junto a [OpenAIRE](https://www.openaire.eu/), está llevando a cabo una prueba piloto de estadísticas distribuidas en el cual Argentina participará junto con otros países de Latinoamerica.

> Nota: tarea relacionada [#92](https://github.com/crai-unrn/DSpace/issues/92)

## Índice
- [DSpace Usage Stats Collector](#dSpace-usage-stats-collector)
    - [Objetivo](#objetivo)
    - [Diseño y desarrollo](#diseño-y-desarrollo)
    - [Aspectos destacados](#aspectos-destacados-del-recopilador)
- [Instalación](#instalación)
    - [Requerimientos previos](#requerimientos-previos)
    - [Instalar con script](#instalar-con-script)
    - [Instalar sin script](#instalar-sin-script)
    - [Post instalación](#post-instalación)

## DSpace Usage Stats Collector
El **Recopilador de estadísticas de uso de DSpace** es un agente de [Python](https://www.python.org/), cuyo propósito es la recopilación y envío de eventos de estadísticas de uso de DSpace a [Matomo](https://matomo.org/)/OpenAIRE, para su futuro procesamiento y análisis.

- Software libre: GNU General Public License v3
- Documentación: <https://dspace-stats-collector.readthedocs.io>

### Objetivo
El recopilador envía datos de uso de los repositorios a un servidor regional externo mediante la emisión de consultas de solo lectura al subsistema de estadísticas [DSpace Solr](https://wiki.lyrasis.org/display/DSDOC6x/SOLR+Statistics).
De esta forma, permite compartir datos sobre el acceso a elementos en repositorios, tales como revistas electrónicas y [sistemas CRIS](https://es.wikipedia.org/wiki/Sistema_de_informaci%C3%B3n_de_investigaci%C3%B3n_actual), con el fin de apoyar la evaluación, gestión y presentación de informes.

El éxito de esta prueba depende de la instalación del componente recopilador en cada repositorio, proporcionando un proceso fácil de usar, no invasivo y confiable para los administradores de repositorios.

Este desarrollo es parte de las tareas de LA Referencia en el proyecto OpenAIRE Advance, cuyo objetivo es construir un piloto sobre el intercambio de datos de uso entre las infraestructuras de ciencia abierta de América Latina y Europa.

### Diseño y desarrollo
El diseño y el desarrollo de este agente recopilador se basó en los siguientes principios:
- Desarrollo colaborativo de código abierto
- Procedimiento de instalación sencillo para usuarios de Linux no expertos sin privilegios de root o superusuario
- Desarrollo capaz de ejecutarse en un sandbox, es decir, ejecutar el recopilador de forma segura y sin peligro de comprometer el resto del sistema operativo.
- Estabilidad y rendimiento
- Compatible con el Servicio de estadísticas de uso de OpenAIRE
- Adaptable a otras plataformas de software

### Aspectos destacados del recopilador
La solución se basa en una arquitectura de "tubería y filtro" con etapas de entrada, filtro y salida para eventos. Este enfoque tiene como objetivo factorizar el problema en componentes independientes, de modo que se puedan agregar/conectar más etapas en el futuro, permitiendo cubrir otras plataformas de software.

En esta primera versión del agente, se implementaron las siguientes etapas para las versiones 4, 5 y 6 de DSpace:
- **Entrada de estadísticas de DSpace Solr**: un componente de entrada inicial consulta el núcleo de estadísticas interno de DSpace Solr (posteriores a una marca de tiempo dada/almacenada) para nuevos eventos de uso (vistas de elementos y/o descargas). Este evento inicial contiene campos para marca de tiempo, ID de elemento, agente de usuario, dirección IP, entre otros.
- **Filtro de robots de COUNTER**: este filtro excluye los eventos generados por robots y rastreadores de Internet, basados ​​en una lista proporcionada por el [proyecto COUNTER](https://www.projectcounter.org/)
- **Filtro de base de datos DSpace**: esta etapa consulta la base de datos relacional interna de DSpace (actualmente solo es compatible con Postgres) para obtener información complementaria del elemento que no está almacenada en el núcleo de Solr, pero que es requerida por las especificaciones OpenAire. Este filtro agrega título de elemento, nombre de archivo de flujo de bits y `oai_identifier` como campos de evento
- **Filtro de API de Matomo**: este filtro transforma los datos recopilados previamente en un conjunto de parámetros requeridos por [Matomo HTTP Tracking API](https://developer.matomo.org/api-reference/tracking-api)
- **Salida del remitente de Matomo**: este filtro almacena en un búfer y envía lotes de eventos al rastreador regional utilizando la función de seguimiento masivo de _Matomo HTTP Tracking API_

## Instalación
### Requerimientos previos
Para la prueba piloto es necesario:
- El repositorio se ejecute bajo el software DSpace en sus versiones 4, 5 o 6.
- Contar con un ID de OpenDOAR. Ejemplo para el RID-UNRN: <https://v2.sherpa.ac.uk/id/repository/4369>
- Verificar si las librerías wget y cron están instaladas en servidor

### Instalar con script
Seguir las instrucciones de <https://dspace-stats-collector.readthedocs.io/en/latest/installation.html>

### Instalar sin script
> Nota: la instalación anterior es mediante la ejecución del script [install-standalone.sh](https://github.com/lareferencia/dspace-stats-collector/blob/master/install-standalone.sh). Como tuve muchos conflictos por temas de permisos, decidí descomponerlo.

#### Crear directorio para el recopilador
```bash
mkdir /var/dspace/dspace-stats-collector
```
> Elegir el directorio que deseen

#### Descargar e instalar [Miniconda](https://docs.conda.io/en/latest/miniconda.html#linux-installers)
```bash
cd /var/dspace/dspace-stats-collector
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh

bash Miniconda3-latest-Linux-x86_64.sh -b -f -p .
```

#### Instalar las dependencias de dspace-stats-collector
```bash
wget https://raw.githubusercontent.com/lareferencia/dspace-stats-collector/master/requirements.txt
./bin/pip install -r requirements.txt
```

#### Instalar paquete dspace-stats-collector
```bash
./bin/pip install dspace-stats-collector
```

#### Instalar archivos de configuración
```bash
./bin/dspace-stats-configure
```

### Post instalación
#### Configurar parámetros de Matomo
Para conseguir la configuración necesaria, se deberá enviar un mail al SNRD (Alberto Apollaro o Paola Azrilevich) con el ID de OpenDOAR.

Una vez conseguida la información, actualizar el archivo `[dspace-stats-collector]/config/default.properties`

#### Ejecutar el recopilador
```bash
./bin/dspace-stats-collector -v -f YYYY-MM-DD
```
> Cambiar YYYY-MM-DD por la fecha que se requiera recopilar y enviar eventos por primera vez

#### Verificar envío de datos
Compruebe si el recopilador está enviando datos a la instancia de Matomo preguntando a su administrador de nodo nacional.

> **[!] Importante [!]**: no ejecutar el siguiente paso sin esta verificación

#### Configurar Cron
El siguiente script agrega una entrada automáticamente en el crontab del usuario
```bash
./bin/dspace-stats-cronify
```

> Nota: El recopilador se ejecuta cada 60 minutos de forma predeterminada
