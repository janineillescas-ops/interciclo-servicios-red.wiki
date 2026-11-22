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


<img width="602" height="248" alt="Imagen21" src="https://github.com/user-attachments/assets/e27a9bb2-2f5e-480a-8cd6-6895894759bb" />



<img width="602" height="245" alt="Imagen22" src="https://github.com/user-attachments/assets/f04a144a-5226-48ee-b5e4-0e3afda77f0f" />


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


<img width="602" height="87" alt="Imagen23" src="https://github.com/user-attachments/assets/6879c7cb-b776-4c77-b306-b7a7235e56e6" />



<img width="487" height="431" alt="24" src="https://github.com/user-attachments/assets/869ea760-6b75-4aba-93e4-543f808ecf3f" />


## 04 Pruebas de Aceptación y Troubleshooting

Verificación en el servidor de que sshd escucha en el puerto 2222:

```bash
ss -tlnp | grep 2222
```


<img width="602" height="360" alt="Imagen24" src="https://github.com/user-attachments/assets/1068eec8-7e99-4c62-affa-d930d07b59c2" />


Prueba desde el cliente (Windows 11) usando el dominio y el puerto personalizado:

```
ssh -p 2222 janine@ssh.illescas.lab
```
<img width="736" height="546" alt="25" src="https://github.com/user-attachments/assets/98db1d60-bd2a-4c84-a063-65991f0f4598" />



Incidente 1: tras cambiar Port 2222, el servicio no arrancó. systemctl status sshd mostró failed con exit status 255 y el servicio quedó reiniciándose en bucle (auto-restart). Causa: SELinux no permite que sshd use el puerto 2222 porque no está registrado como puerto SSH. Solución: registrar el puerto con semanage port -a -t ssh_port_t -p tcp 2222, abrirlo en firewalld y reiniciar el servicio. Después sshd quedó active (running) y escuchando en el 2222.

<img width="602" height="387" alt="Imagen25" src="https://github.com/user-attachments/assets/7739d503-af11-4f40-b4ba-ef27f961c8b9" />

<img width="602" height="323" alt="Imagen26" src="https://github.com/user-attachments/assets/eaea1abf-ba63-4938-9144-77a2de96bee9" />



Incidente 2: al probar la conexión desde Windows, ssh respondió "Could not resolve hostname ssh.illescas.lab: Host desconocido". Windows estaba consultando al router (192.168.0.1) en lugar del DNS propio (192.168.0.108). Solución: volver a configurar 192.168.0.108 como DNS preferido en el adaptador, ejecutar ipconfig /flushdns y repetir la conexión.
