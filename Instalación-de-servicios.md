# Monitoreo
## Monitoreo: Prevención/Detección de intrusiones
Un ​ sistema de detección de intrusiones (IDS) es un programa de detección de accesos no autorizados a un computador o a una red, es decir cuando la violación a la seguridad ya fue explotada. Un ​ sistema de prevención de intrusos ​ (IPS) es un software que ejerce el control de acceso en una red informática para proteger a los sistemas computacionales de ataques y abusos.

[Snort](https://www.snort.org/) es un IDS que implementa un motor de detección de ataques y escaneo de puertos. Permite registrar, alertar y responder ante cualquier anomalía previamente definida.

Por otro lado, [Fail2Ban](https://www.fail2ban.org/wiki/index.php/Main_Page) es un IPS que protege a los servidores de ataques por fuerza bruta. Opera monitoreando distintos archivos de logs (p.e. de apache, de intentos de conexiones), y es usado más comúnmente para bloquear direcciones de IP (actualizando el firewall, típicamente utilizando ​ iptables​ ) que pertenecen a hosts que intentan violar la seguridad del sistema.

Instalar fail2ban

```sh
apt-get install fail2ban
```

Crear el archivo de configuración. Para ello, copiar la plantilla original `jail.conf` en un archivo local que llamaremos `jail.local`

```sh
cp -p /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```

> La opción **-p** preserva los permisos, el propietario, el grupo y los tiempos de los ficheros originales

El archivo de configuración se organiza en partes diferenciadas llamadas _jaulas_, o jails en inglés, cada una de las cuales protege una cosa diferente. De forma predeterminada fail2ban viene con unas cuantas jails activadas, por ejemplo:

```sh
[sshd]
enabled  = true
port     = ssh
```

> Activar la jail [sshd] con la opción `enabled = true`, la cuál opera en el servicio ssh (puerto 22 por defecto).

Por último, habilitar y ejecutar una instancia del fail2ban

```sh
systemctl enable fail2ban && systemctl start fail2ban
```

Para ver el estado del servicio de fail2ban

```sh
fail2ban-client status
```

Para consultar las IP’s bloqueadas por fail2ban

```sh
iptables -L -n
```
