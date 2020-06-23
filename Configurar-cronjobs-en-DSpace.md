## Cronjobs
Dentro de las tareas de línea de comandos, existen un conjunto de ellas que necesitan ejecutarse frecuentemente a través del uso de [cronjobs](https://en.wikipedia.org/wiki/Cron#Overview). En sistemas basados en Debian, existen [configuraciones de cronjobs a distintos niveles](https://debian-administration.org/article/56/Command_scheduling_with_cron), pero en particular, nuestras configuraciones de cronjobs las tendremos _centralizadas_ en archivos bajo el directorio `/etc/cron.d/`.

### Cronjob de backups de DSpace

Basados en el archivo de backups de [CICBA](https://github.com/CICBA/DSpace/blob/master/dspace/config/cron.d-backups) y [SeDICI](https://github.com/sedici/DSpace/blob/sedici_master/extra/httpd/cron.d-backups-sedici)

```bash
# /etc/cron.d/backups-rid: crontab fragment for RID Backups

#-----------------
# GLOBAL VARIABLES
#-----------------
# Shell to use
SHELL=/bin/sh

# Add all major 'bin' directories to path
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

DSPACE_BACKUP_DIR=/var/dspace/backups
DSPACE_INSTALL_DIR=/var/dspace/install
MAILTO=rid@unrn.edu.ar

SOLR_SERVER=127.0.0.1/solr

OFFSITE_NFS_DIR=

DATESTR=date +%Y-%m-%d_%H%M

#-----------------
# SYSTEM
#-----------------
1 12 3,24 * *   root    tar --directory / -czf $DSPACE_BACKUP_DIR/etc/etc.backup.$($DATESTR).tgz etc/
0 6 * * *	root	{ rsync -avz --exclude install/solr/*/data /var/dspace $OFFSITE_NFS_DIR ; echo "Completa el rsync a las $($DATESTR)" ; } > /var/log/rsync-a-jursoc.log

#-----------------
# DSPACE
#-----------------
# TODO: Crear archivo do_pgdump.sh
# Backups de la base de datos postgres de RID-UNRN rid@unrn.edu.ar (todos los días de la semana a las 20:00hs y todos los primero de mes)
# 0 20 1 * 1,2,3,4,5      dspace  sh $DSPACE_BACKUP_DIR/do_pgdump.sh -q

# Rotación de backups de postgres (todos los dias a las 05:00hs). Se eliminan aquellos mas antiguos a 30 dias de creación, pero se conservan los de primero de cada mes 
0 5 * * 1,2,3,4,5       dspace  find $DSPACE_BACKUP_DIR/postgres -maxdepth 1 -name "dspace_rid-20??-??-??*.gz" -mtime +30 -not -name "dspace_rid-20??-??-01*.gz" -exec rm {} \; > /dev/null

# Backup en AIP una vez por semana
5 23 * * sun	dspace	date && $DSPACE_INSTALL_DIR/bin/dspace packager -d -a -t AIP -e $MAILTO -u -i 20.500.12049/0 $DSPACE_BACKUP_DIR/aip/aip-site.zip && date

#-----------------
# CONFIG
#-----------------
# Backups de configuraciones (todos los 1ro de mes a las 4:38hs)
38 4 2 * *	root	tar --directory $DSPACE_INSTALL_DIR -czf $DSPACE_BACKUP_DIR/config/config.backup.$($DATESTR).tgz config/

#-----------------
# SOLR
#-----------------
#backups de cores de solr. Todos los días a las 5AM. 
0 5 * * *	root	{ echo "Realizo backup del core statistics a las $($DATESTR)"; wget -q -O - "http://$SOLR_SERVER/statistics/replication?command=backup&location=$DSPACE_BACKUP_DIR/solr/statistics/&numberToKeep=3"; }>> $DSPACE_INSTALL_DIR/log/solr-backups.log  
5 5 * * *	root	{ echo "Realizo backup del core oai a las $($DATESTR)"; wget -q -O - "http://$SOLR_SERVER/oai/replication?command=backup&location=$DSPACE_BACKUP_DIR/solr/oai/&numberToKeep=3"; }>> $DSPACE_INSTALL_DIR/log/solr-backups.log  
10 5 * * *	root	{ echo "Realizo backup del core search a las $($DATESTR)"; wget -q -O - "http://$SOLR_SERVER/search/replication?command=backup&location=$DSPACE_BACKUP_DIR/solr/search/&numberToKeep=3"; }>> $DSPACE_INSTALL_DIR/log/solr-backups.log
```

**Extras**
- Ver archivo do_pgdump.sh con los comandos para generar el dump de la base de datos en [Backups: Base de datos](https://github.com/crai-unrn/DSpace/issues/74)
- Ver crontab de SOLR en [Backups: Solr (core 'statistics')](https://github.com/crai-unrn/DSpace/issues/75)

### Cronjob de tareas programadas de DSpace `dspace-config`

Basados en los archivos de cronjobs de [Scheduled Tasks via Cron](https://wiki.lyrasis.org/display/DSDOC6x/Scheduled+Tasks+via+Cron) y del [archivo del repositorio CICBA](https://github.com/CICBA/DSpace/blob/master/dspace/config/cron.d-dspace)

```bash
# /etc/cron.d/dspace-config: crontab fragment for dspace
# Edit this file to introduce tasks to be run by cron.
# 
# Each task to run has to be defined through a single line
# indicating with different fields when the task will be run
# and what command to run for the task
# 
# To define the time you can provide concrete values for
# minute (m), hour (h), day of month (dom), month (mon),
# and day of week (dow) or use '*' in these fields (for 'any').# 
# Notice that tasks will be started based on the cron's system
# daemon's notion of time and timezones.
# 
# Output of the crontab jobs (including errors) is sent through
# email to the user the crontab file belongs to (unless redirected).
# 
# For more information see the manual pages of crontab(5) and cron(8)
# 
# m h  dom mon dow   command

#-----------------
# GLOBAL VARIABLES
#-----------------
# Shell to use
SHELL=/bin/sh
 
# Add all major 'bin' directories to path
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
 
# Set JAVA_OPTS with defaults for DSpace Cron Jobs.
JAVA_OPTS="-Xmx1024M -Dfile.encoding=UTF-8"

# Full path of your local DSpace Installation (e.g. /home/dspace or /dspace or similar)
DSPACE=/var/dspace/install

# TODO: GeoIP2 License Key used for download Geolitev2 IP database (https://blog.maxmind.com/2019/12/18/significant-changes-to-accessing-and-using-geolite2-databases/)
GEOLITEv2_LICENSE_KEY=XXX-YYY-ZZZ
 
#--------------
# HOURLY TASKS (Recommended to be run multiple times per day, if possible)
# At a minimum these tasks should be run daily.
#--------------
 
# Regenerate DSpace Sitemaps every 8 hours (12AM, 8AM, 4PM).
# SiteMaps ensure that your content is more findable in Google, Google Scholar, and other major search engines.
0 0,8,16 * * *	dspace	$DSPACE/bin/dspace generate-sitemaps > /dev/null

# Update the OAI-PMH index with the newest content 4 times per hour
1 9,12,15,19 * * * 	dspace	$DSPACE/bin/dspace oai import > /dev/null
 
#----------------
# DAILY TASKS
# (Recommended to be run once per day. Feel free to tweak the scheduled times below.)
#----------------

# Update the OAI-PMH index with the newest content (and re-optimize that index) at midnight every day
# (This ensures new content is available via OAI-PMH and ensures the OAI-PMH index is optimized for better performance)
0 6 * * * 	dspace	$DSPACE/bin/dspace oai import -o > /dev/null

# Clean and Update the Discovery indexes at midnight every day
# (This ensures that any deleted documents are cleaned from the Discovery search/browse index)
0 0 * * *	dspace	$DSPACE/bin/dspace index-discovery > /dev/null
 
# Re-Optimize the Discovery indexes at 12:30 every day
# (This ensures that the Discovery Solr Index is re-optimized for better performance)
30 0 * * *	dspace	$DSPACE/bin/dspace index-discovery -o > /dev/null
 
# Mark Web Spiders from DSpace Statistics Solr Index at 01:00 every day
# (This removes any known web spiders from your usage statistics)
0 1 * * *	dspace	$DSPACE/bin/dspace stats-util -m 

# Cleanup & Re-Optimize DSpace Statistics Solr Index at 01:30 every day
# (This ensures that the Statistics Solr Index is re-optimized for better performance)
30 1 * * *	dspace	$DSPACE/bin/dspace stats-util -f && $DSPACE/bin/dspace stats-util -o > /dev/null
 
# Send out subscription e-mails at 02:00 every day
# (This sends an email to any users who have "subscribed" to a Collection, notifying them of newly added content.)
0 2 * * *	dspace	$DSPACE/bin/dspace sub-daily
 
# Run the media filter at 01:01 and 17:01 every day.
# (This task ensures that thumbnails are generated for newly add images,
# and also ensures full text search is available for newly added PDF/Word/PPT/HTML documents)
#1 1,17 * * *    dspace  $DSPACE/bin/dspace filter-media -m50 -q > /dev/null 

# Run any Curation Tasks queued from the Admin UI at 04:00 every day
# (Ensures that any curation task that an administrator "queued" from the Admin UI is executed
# asynchronously behind the scenes)
#0 4 * * *	dspace	$DSPACE/bin/dspace curate -q admin_ui
 
#----------------
# WEEKLY TASKS
# (Recommended to be run once per week, but can be run more or less frequently, based on your local needs/policies)
#----------------
# Run the checksum checker at 04:00 every Saturday
# By default it runs through every file (-l) and also prunes old results (-p)
# (This re-verifies the checksums of all files stored in DSpace. If any files have been changed/corrupted, checksums will differ.)
0 4 * * 6	dspace	$DSPACE/bin/dspace checker -l -p
# NOTE: LARGER SITES MAY WISH TO USE DIFFERENT OPTIONS. The above "-l" option tells DSpace to check *everything*.
# If your site is very large, you may need to only check a portion of your content per week. The below commented-out task
# would instead check all the content it can within *one hour*. The next week it would start again where it left off.
#0 4 * * 0 $DSPACE/bin/dspace checker -d 1h -p
  
# Mail the results of the checksum checker (see above) to the configured "mail.admin" at 05:00 every Sunday.
# (This ensures the system administrator is notified whether any checksums were found to be different.)
0 5 * * 0	dspace	$DSPACE/bin/dspace checker-emailer
 
#----------------
# MONTHLY TASKS
# (Recommended to be run once per month, but can be run more or less frequently, based on your local needs/policies)
#----------------
# Permanently delete any bitstreams flagged as "deleted" in DSpace, on the first of every month at 01:00
# (This ensures that any files which were deleted from DSpace are actually removed from your local filesystem.
#  By default they are just marked as deleted, but are not removed from the filesystem.)
0 1 1 * *	dspace	$DSPACE/bin/dspace cleanup > /dev/null

# Actualiza de la BD de Geolite el día 2 de cada mes 
#0 5 2 * *       dspace  wget -qO- "https://download.maxmind.com/app/geoip_download?edition_id=GeoLite2-City&license_key=$GEOLITEv2_LICENSE_KEY&suffix=tar.gz" | tar --wildcards --directory $DSPACE/config/ -xz "GeoLite2-City_*/GeoLite2-City.mmdb" --strip-components 1
 
#----------------
# YEARLY TASKS (Recommended to be run once per year)
#----------------
# At 2:00AM every January 1, "shard" the DSpace Statistics Solr index.
# This ensures each year has its own Solr index, which improves performance.
# NOTE: This is scheduled here for 2:00AM so that it happens *after* the daily cleaning & re-optimization of this index.
0 2 1 1 *	dspace	$DSPACE/bin/dspace stats-util -s
```

Algunas de las tareas ejecutadas desde las cronjobs son las siguientes:
- `/bin/dspace generate-sitemaps`: a través de este comando actualizamos el arbol de páginas o [sitemap](https://wiki.lyrasis.org/display/DSDOC6x/Installing+DSpace#InstallingDSpace-GoogleandHTMLsitemaps) de nuestro sitio para favorecer una mejor indexación del sitio por parte de los motores de búsqueda como Google, Bing, DuckDuckGo, etc.
- `/bin/dspace index-discovery`: a través de este comando se actualiza el índice de búsqueda ('search') con los últimos cambios sobre los DSpaceObjects en el repositorio.
- `/bin/dspace index-discovery -o`: a través de este comando se optimiza el índice de búsqueda.
- `/bin/dspace sub-daily`: a través de este comando se realiza el envío de emails a los usuarios suscriptos a una colección o comunidad.
- `/bin/dspace oai import`: a través de este comando se actualiza el índice SOLR utilzado por la aplicación OAI 2.1 ('oai') con los últimos cambios sobre los DSpaceObjects en el repositorio.

Para más información ver <https://wiki.lyrasis.org/display/DSDOC6x/Command+Line+Operations>

### Validar sintaxis de cronjobs

Para validar las sintaxis de las cronjobs de forma inmediata, podemos utilizar una herramienta llamada [chkcrontab](https://pypi.org/project/chkcrontab/). Ej:

```bash
./chkcrontab /etc/cron.d/cron_file
```