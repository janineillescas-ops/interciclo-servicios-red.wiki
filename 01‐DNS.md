## 01 Arquitectura y Requisitos

Servidor DNS autoritativo para la zona directa `illescas.lab`, implementado con BIND (servicio `named`). También reenvía las consultas externas a 8.8.8.8.

| Elemento | Valor |
|---|---|
| Hostname | srv-illescas |
| IP del servidor | 192.168.0.108 |
| Puerto | 53 (UDP/TCP) |
| Paquetes | bind, bind-utils |
| Archivo de configuración | /etc/named.conf |
| Archivo de zona | /var/named/illescas.lab.zone |
| Respaldo | /root/backups_interciclo/ |

Registros de la zona:

| Nombre | Tipo | Valor |
|---|---|---|
| illescas.lab | NS | ns1.illescas.lab |
| ns1 | A | 192.168.0.108 |
| web | A | 192.168.0.108 |
| ssh | A | 192.168.0.108 |
| admin | A | 192.168.0.108 |

## 02 Despliegue y Configuración

Respaldo previo de named.conf:

<img width="602" height="116" alt="Imagen7" src="https://github.com/user-attachments/assets/3a24db99-009e-4352-93df-812a9cff4943" />


```bash
cp -a /etc/named.conf /root/backups_interciclo/named.conf.bak_$(date +%Y%m%d_%H%M%S)
```

Cambios en /etc/named.conf, dentro del bloque options:

```
listen-on port 53 { 127.0.0.1; 192.168.0.108; };
allow-query     { localhost; 192.168.0.0/24; };
recursion yes;
allow-recursion { localhost; 192.168.0.0/24; };
forwarders { 8.8.8.8; };
```

Declaración de la zona, al final de named.conf:

<img width="602" height="132" alt="Imagen8" src="https://github.com/user-attachments/assets/82aebe50-9314-43a7-b61d-db689a1ba219" />


```
zone "illescas.lab" IN {
    type master;
    file "illescas.lab.zone";
    allow-update { none; };
};
```

Archivo de zona /var/named/illescas.lab.zone:

```
$TTL 86400
@   IN SOA ns1.illescas.lab. admin.illescas.lab. (
        2026112101 ; serial
        3600       ; refresh
        1800       ; retry
        604800     ; expire
        86400 )    ; minimum
@       IN NS ns1.illescas.lab.
ns1     IN A  192.168.0.108
web     IN A  192.168.0.108
ssh     IN A  192.168.0.108
admin   IN A  192.168.0.108
```

Permisos, contexto SELinux y validación:

```bash
chown root:named /var/named/illescas.lab.zone
chmod 640 /var/named/illescas.lab.zone
restorecon -v /var/named/illescas.lab.zone
named-checkconf
named-checkzone illescas.lab /var/named/illescas.lab.zone
```

Habilitar y arrancar el servicio:

```bash
systemctl enable --now named
systemctl status named
```

[CAPTURA: respaldo de named.conf con ls -l /root/backups_interciclo/]

[CAPTURA: named-checkconf y named-checkzone con resultado OK]

## 03 Aseguramiento Seguridad SELinux/Firewall

Se habilitó únicamente el servicio dns en firewalld:

```bash
firewall-cmd --permanent --add-service=dns
firewall-cmd --reload
firewall-cmd --list-all
```

Se retiraron los servicios que este examen no usa (cockpit y ntp):

```bash
firewall-cmd --permanent --remove-service=cockpit
firewall-cmd --permanent --remove-service=ntp
firewall-cmd --reload
```

SELinux se mantuvo en modo Enforcing. Al archivo de zona solo se le restauró el contexto correcto con restorecon.

```bash
getenforce
```

<img width="602" height="471" alt="Imagen9" src="https://github.com/user-attachments/assets/5cdbeda5-0d0c-4fc6-82ea-c2075061847f" />


## 04 Pruebas de Aceptación y Troubleshooting

Prueba desde el servidor:

```bash
dig @192.168.0.108 web.illescas.lab
dig @192.168.0.108 illescas.lab NS
```


<img width="602" height="403" alt="Imagen10" src="https://github.com/user-attachments/assets/b2305880-6570-4834-9344-77d22d07835b" />


Prueba desde el cliente (Windows 11), usando el servidor DNS configurado en el adaptador de red:

```
nslookup web.illescas.lab
nslookup ssh.illescas.lab
```

<img width="602" height="368" alt="Imagen12" src="https://github.com/user-attachments/assets/a274d8f4-1bff-429b-a5cb-09925bd06d58" />

<img width="602" height="359" alt="Imagen13" src="https://github.com/user-attachments/assets/64f3f789-8593-4bbd-a5c4-692914f5d28a" />


Nota: en nslookup aparece "Servidor: UnKnown" porque la zona no tiene resolución inversa. No afecta a la resolución directa.

Incidente: desde Windows, nslookup respondió "Non-existent domain" y el navegador mostró DNS_PROBE_FINISHED_NXDOMAIN. En la salida se veía que el servidor consultado era 192.168.0.1 (el router) y no 192.168.0.108. Causa: Windows había restablecido el DNS manual al reconectarse al Wi-Fi. Solución: volver a configurar como DNS preferido 192.168.0.108 en el adaptador, ejecutar ipconfig /flushdns y repetir la prueba.

<img width="392" height="445" alt="14" src="https://github.com/user-attachments/assets/61d49cd8-e840-4fc0-a8d3-ce606dcd63e2" />


Observación: ejecutar nslookup dentro de la VM devuelve NXDOMAIN porque la VM consulta 8.8.8.8 (DNS de Google), que no conoce la zona privada. Para probar desde la VM se usa dig apuntando al servidor propio.

