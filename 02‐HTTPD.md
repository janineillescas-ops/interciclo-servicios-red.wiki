## 02 Despliegue y Configuración

**Hostname:**
```bash
hostnamectl set-hostname srv-illescas
```

**Respaldo de la conexión de red (antes de modificarla):**
```bash
cp -a /etc/NetworkManager/system-connections/ /root/backups_interciclo/system-connections.bak_$(date +%Y%m%d_%H%M%S)
```

**IP estática:**
```bash
nmcli con mod "enp0s3" ipv4.method manual ipv4.addresses 192.168.0.108/24 ipv4.gateway 192.168.0.1 ipv4.dns "8.8.8.8"
nmcli con up "enp0s3"
```

**Instalación de paquetes:**
```bash
dnf install -y bind bind-utils httpd openssh-server policycoreutils-python-utils
```
