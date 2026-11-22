## 01 Arquitectura y Requisitos

Servicio de acceso remoto seguro mediante OpenSSH (servicio `sshd`), configurado en un puerto personalizado y consumido desde el cliente con el nombre de dominio `ssh.illescas.lab`.

| Elemento | Valor |
|---|---|
| Hostname | srv-illescas |
| IP del servidor | 192.168.0.108 |
| Puerto SSH | 2222 (TCP), en lugar del 22 |
| Paquete | openssh-server |
| Archivo de configuración | /etc/ssh/sshd_config |
| Respaldo | /root/backups_interciclo/ |
| Cliente | Windows 11 (PowerShell) |

## 02 Despliegue y Configuración

Respaldo previo de la configuración:

```bash
cp -a /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.bak_$(date +%Y%m%d_%H%M%S)
ls -l /root/backups_interciclo/
```

Cambio de puerto en /etc/ssh/sshd_config:

```
Port 2222
```

Verificación de que no hay otra línea Port que lo sobrescriba y de la sintaxis del archivo:

```bash
grep -ri "^Port" /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
sshd -t
```

Reinicio del servicio:

```bash
systemctl restart sshd
systemctl status sshd
```

[CAPTURA: respaldo de sshd_config con ls -l /root/backups_interciclo/]

[CAPTURA: grep del Port 2222 y sshd -t sin errores]

## 03 Aseguramiento Seguridad SELinux/Firewall

SELinux solo permite que sshd escuche en puertos etiquetados como ssh_port_t. Se registró el puerto 2222 con esa etiqueta, sin desactivar SELinux:

```bash
semanage port -a -t ssh_port_t -p tcp 2222
semanage port -l | grep ssh
```

En firewalld se abrió el puerto 2222/tcp:

```bash
firewall-cmd --permanent --add-port=2222/tcp
firewall-cmd --reload
```

Una vez comprobada la conexión por el puerto 2222, se cerró el puerto 22 retirando el servicio ssh:

```bash
firewall-cmd --permanent --remove-service=ssh
firewall-cmd --reload
firewall-cmd --list-all
getenforce
```

[CAPTURA: semanage port -l | grep ssh con el 2222]

[CAPTURA: firewall-cmd --list-all con 2222/tcp y sin ssh, y getenforce en Enforcing]

## 04 Pruebas de Aceptación y Troubleshooting

Verificación en el servidor de que sshd escucha en el puerto 2222:

```bash
ss -tlnp | grep 2222
```

[CAPTURA: ss -tlnp mostrando sshd en 0.0.0.0:2222]

Prueba desde el cliente (Windows 11) usando el dominio y el puerto personalizado:

```
ssh -p 2222 janine@ssh.illescas.lab
```

[CAPTURA: PowerShell con el comando y el prompt janine@srv-illescas]

Incidente 1: tras cambiar Port 2222, el servicio no arrancó. systemctl status sshd mostró failed con exit status 255 y el servicio quedó reiniciándose en bucle (auto-restart). Causa: SELinux no permite que sshd use el puerto 2222 porque no está registrado como puerto SSH. Solución: registrar el puerto con semanage port -a -t ssh_port_t -p tcp 2222, abrirlo en firewalld y reiniciar el servicio. Después sshd quedó active (running) y escuchando en el 2222.

[CAPTURA: systemctl status sshd con el error antes de aplicar semanage]

Incidente 2: al probar la conexión desde Windows, ssh respondió "Could not resolve hostname ssh.illescas.lab: Host desconocido". Windows estaba consultando al router (192.168.0.1) en lugar del DNS propio (192.168.0.108). Solución: volver a configurar 192.168.0.108 como DNS preferido en el adaptador, ejecutar ipconfig /flushdns y repetir la conexión.

[CAPTURA: error de ssh "Could not resolve hostname"]