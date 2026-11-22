## 01 Arquitectura y Requisitos

Servidor web Apache (servicio `httpd`), accesible desde el cliente mediante el nombre de dominio `web.illescas.lab`, que resuelve el servidor DNS de la página 01-DNS.

| Elemento | Valor |
|---|---|
| Hostname | srv-illescas |
| IP del servidor | 192.168.0.108 |
| Puerto | 80 (TCP) |
| Paquete | httpd |
| Página por defecto | /usr/share/httpd/noindex/index.html |
| Configuración de la página de bienvenida | /etc/httpd/conf.d/welcome.conf |
| Respaldo | /root/backups_interciclo/ |

## 02 Despliegue y Configuración

Respaldo previo de la página de prueba antes de editarla:

```bash
cp -a /usr/share/httpd/noindex/index.html /root/backups_interciclo/noindex_index.html.bak_$(date +%Y%m%d_%H%M%S)
```

Habilitar y arrancar el servicio:

```bash
systemctl enable --now httpd
systemctl status httpd
```

Se mantuvo la página de prueba por defecto de Apache y solo se agregó el apellido en el encabezado, para identificar la autoría:

```bash
sed -i 's|HTTP Server Test Page|HTTP Server Test Page - Illescas|g' /usr/share/httpd/noindex/index.html
restorecon -v /usr/share/httpd/noindex/index.html
```

<img width="602" height="563" alt="Imagen14" src="https://github.com/user-attachments/assets/99fc80aa-8995-473d-a424-6e2627deda1f" />


<img width="602" height="432" alt="Imagen15" src="https://github.com/user-attachments/assets/bb55b3b8-6a41-4fe7-8e0c-6be71d12f4e6" />


## 03 Aseguramiento Seguridad SELinux/Firewall

Se habilitó únicamente el servicio http en firewalld:

```bash
firewall-cmd --permanent --add-service=http
firewall-cmd --reload
firewall-cmd --list-all
```

SELinux se mantuvo en modo Enforcing. Se restauró el contexto de la página editada con restorecon.

```bash
getenforce
```

<img width="602" height="563" alt="Imagen17" src="https://github.com/user-attachments/assets/7f6df2c0-9f3b-40b6-a569-14869d02414d" />


## 04 Pruebas de Aceptación y Troubleshooting

Prueba desde el servidor:

```bash
curl -I http://localhost
curl -I http://192.168.0.108
```

La respuesta es HTTP/1.1 403 Forbidden con el encabezado Server: Apache/2.4.63 (CentOS Stream). Es el comportamiento normal de la página de prueba por defecto de CentOS cuando no existe un index.html propio.


Prueba desde el cliente (Windows 11), con el navegador y el dominio:

```
http://web.illescas.lab
```


<img width="602" height="608" alt="Imagen18" src="https://github.com/user-attachments/assets/60a2cfec-935a-4b0c-8b52-90e766da1faa" />
<img width="602" height="315" alt="Imagen19" src="https://github.com/user-attachments/assets/28b073bd-1bf6-45e7-9daa-f421866221b5" />


Incidente: el navegador mostró DNS_PROBE_FINISHED_NXDOMAIN al abrir el dominio. Aunque el servicio web respondía bien con curl, Windows estaba consultando al router (192.168.0.1) y no al servidor DNS propio, y Chrome tenía activado el DNS seguro. Solución: configurar como DNS preferido 192.168.0.108 en el adaptador de red, ejecutar ipconfig /flushdns y desactivar "Usar DNS seguro" en el navegador. Tras esto la página cargó correctamente por dominio.

<img width="602" height="205" alt="Imagen20" src="https://github.com/user-attachments/assets/3054bc02-04ff-4c55-a897-b9a32b7ed9f2" />
