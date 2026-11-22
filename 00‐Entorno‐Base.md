


## 01 Arquitectura y Requisitos

Esta página documenta la preparación del servidor antes de instalar los servicios: identificación del nodo, direccionamiento IP, conectividad a Internet y respaldos.

| Elemento | Valor |
|---|---|
| Sistema operativo | CentOS Stream 10 |
| Hostname | srv-illescas |
| Usuario | janine |
| Interfaz | enp0s3 |
| IP estática | 192.168.0.108/24 |
| Puerta de enlace | 192.168.0.1 |
| Directorio de respaldos | /root/backups_interciclo/ |

## 02 Despliegue y Configuración

Hostname:

<img width="512" height="372" alt="Imagen1" src="https://github.com/user-attachments/assets/bb75a71c-39ab-4df9-8bdc-89cf6304ca46" />

```bash
hostnamectl set-hostname srv-illescas
```

Creación del directorio de respaldos:

```bash
mkdir -p /root/backups_interciclo
```

Respaldo de la configuración de red, antes de modificarla:

<img width="602" height="137" alt="Imagen2" src="https://github.com/user-attachments/assets/8d67a0e5-aa63-4757-a905-d5307a9d974a" />


```bash
cp -a /etc/NetworkManager/system-connections/ /root/backups_interciclo/system-connections.bak_$(date +%Y%m%d_%H%M%S)
```

IP estática:

<img width="602" height="261" alt="Imagen3" src="https://github.com/user-attachments/assets/cd38f8b4-8198-4f00-80ee-3d0ee94984b7" />

```bash
nmcli con mod "enp0s3" ipv4.method manual ipv4.addresses 192.168.0.108/24 ipv4.gateway 192.168.0.1 ipv4.dns "8.8.8.8"
nmcli con up "enp0s3"
```

Instalación de paquetes:

```bash
dnf install -y bind bind-utils httpd openssh-server policycoreutils-python-utils
```

## 03 Aseguramiento Seguridad SELinux/Firewall

Esta página prepara el entorno. Las reglas de firewalld y SELinux de cada servicio se documentan en las páginas 01-DNS, 02-HTTPD y 03-SSH.

SELinux se mantuvo activo durante todo el proceso:

```bash
getenforce
```

Resultado: Enforcing

[CAPTURA: getenforce]

## 04 Pruebas de Aceptación y Troubleshooting

Identificación del nodo:

```bash
whoami
hostname
ip a
```

[CAPTURA: whoami, hostname e ip a]

Conectividad a Internet con 10 paquetes:

```bash
ping -c 10 8.8.8.8
```

[CAPTURA: ping con 0% packet loss]

Respaldos realizados:

```bash
ls -l /root/backups_interciclo/
```

[CAPTURA: listado de respaldos]

Incidente: al hacer el respaldo copié un comando de ejemplo con la ruta /ruta/archivo y cp respondió que el fichero no existía. En otro intento, un espacio de más en la ruta (system-connections /) hizo que cp interpretara dos orígenes y fallara. Solución: escribir la ruta real y sin espacios extra.