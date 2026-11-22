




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

<img width="396" height="50" alt="Captura de pantalla 2026-11-22 015707" src="https://github.com/user-attachments/assets/cbf75687-7c31-40b5-89f2-e96a6e659fc9" />



## 04 Pruebas de Aceptación y Troubleshooting

Identificación del nodo:

```bash
whoami
hostname
ip a
```

<img width="512" height="372" alt="Imagen1" src="https://github.com/user-attachments/assets/275f86c9-2ea0-442f-a1c3-3ee0ae0d3070" />

<img width="602" height="261" alt="Imagen3" src="https://github.com/user-attachments/assets/c246ed84-98c5-456c-8e84-07fdbcfd0e07" />

Conectividad a Internet con 10 paquetes:

```bash
ping -c 10 8.8.8.8
```

<img width="567" height="360" alt="Imagen4" src="https://github.com/user-attachments/assets/323725dc-8121-4974-ae1c-d5cd31b13e9d" />


Respaldos realizados:

```bash
ls -l /root/backups_interciclo/
```


<img width="602" height="105" alt="Imagen5" src="https://github.com/user-attachments/assets/f7da6ce9-d7dc-4593-a671-346f865b64fe" />


Incidente: al hacer el respaldo copié un comando de ejemplo con la ruta /ruta/archivo y cp respondió que el fichero no existía. En otro intento, un espacio de más en la ruta (system-connections /) hizo que cp interpretara dos orígenes y fallara. Solución: escribir la ruta real y sin espacios extra.

<img width="602" height="229" alt="Imagen6" src="https://github.com/user-attachments/assets/cec4fe87-39bf-4005-90b9-91fa31b24530" />
