### SERVIDOR DNS

**OBJETIVOS:**

Configuración del servicio DNS es establecer un sistema de resolución de nombres de dominio en un entorno local, permitiendo la conversión de nombres de dominio en direcciones IP. Esto facilita la comunicación entre los dispositivos de la red y garantiza el acceso eficiente a servicios como páginas web y correo electrónico.

**INTRODUCCIÓN:**

El examen práctico incluye la configuración de un servicio DNS en CentOS para un dominio local. Se debe asegurar su correcto funcionamiento y permitir que una página web alojada en Apache utilice el DNS para la resolución de nombres.

**DESARROLLO:**

Para la realización del examen práctico de recuperación, seguimos una serie de pasos organizados para implementar correctamente los servicios solicitados en un servidor CentOS. A continuación, detallamos el proceso llevado a cabo en cada etapa:

**1. Preparación del Entorno.**

Instalamos y configuramos una máquina virtual con CentOS para simular un servidor.

Verificamos la conectividad de red y asignamos una dirección IP estática al servidor.

![ipestatica](https://github.com/user-attachments/assets/e9348ab0-c7c0-4728-be5e-f503e4e6fb87)



**2. Implementación del Servicio DNS.**

Instalamos y configuramos un servidor DNS para resolver un dominio local.

* Actualizar el sistema:

`sudo dnf update -y`

* Instalar el servidor DNS (BIND):


`sudo dnf install -y bind bind-utils`

* Habilitar y arrancar el servicio:

`sudo systemctl start named`

`sudo systemctl enable named`

`sudo systemctl restart named`

`sudo systemctl status named`

* Configurar el firewall de la máquina virtual para permitir el tráfico del servidor DNS:

`sudo firewall-cmd --add-service=dns --permanent`

`sudo firewall-cmd --reload`

* Editar el archivo /etc/sysconfig/network-scripts/ifcfg-enp0s3:

`sudo nano /etc/sysconfig/network-scripts/ifcfg-enp0s3`

* Contenido que debería tener el archivo /etc/sysconfig/network-scripts/ifcfg-enp0s3:

`TYPE=Ethernet`

`BOOTPROTO=none`

`NAME=enp0s3`

`DEVICE=enp0s3`

`ONBOOT=yes`

`IPADDR=192.168.18.83`

`PREFIX=24`

`GATEWAY=192.168.18.1`

`DNS1=192.168.18.83`

`DNS2=8.8.8.8`

`DOMAIN=sistemasnida.es`

* Después de haber editado el editado el archivo, ejecutar el siguiente comando:

`sudo systemctl restart NetworkManager`

* Editar el archivo /etc/NetworkManager/NetworkManager.conf:

`sudo nano /etc/NetworkManager/NetworkManager.conf`

Contenido que debería tener el archivo:

`[main]`

`dns=none`

* Después de haber editado el editado el archivo, ejecutar el siguiente comando:

`sudo systemctl restart NetworkManager`

* Editar el archivo /etc/resolv.conf:

`sudo nano /etc/resolv.conf`


 * Configurar BIND:

Editar el archivo principal de configuración:

`sudo nano /etc/named.conf`

Modificando las siguientes líneas para permitir consultas de red local:

Asignando ip´s.

![2do](https://github.com/user-attachments/assets/26342048-6b58-48fe-95cf-ebf9899c77e3)


* Crear el archivo de Dominio

`sudo nano /var/named/es-operativos.com.zone`

* Crear Dominio:

Y asignar ip´s para subdominios:


![1ero](https://github.com/user-attachments/assets/bdb5d638-f156-4504-adbe-ba12d4f0b93e)

![22](https://github.com/user-attachments/assets/78324e19-e07a-4e5b-9271-84d75361da81)


Editar el archivo /var/named/db.20.168.192:


![3ero](https://github.com/user-attachments/assets/be55b985-fdea-4279-b263-f9e952541685)



* Asignar permisos correctos:

`sudo chown named:named /var/named/es-operativos.com.zone`

`sudo chmod 640 /var/named/es-operativos.com.zone`

* Reiniciar y probar el servicio:

`sudo systemctl restart named`

`sudo systemctl status named`

* Abrir el firewall para permitir consultas DNS:

`sudo firewall-cmd --add-service=dns --permanent`

`sudo firewall-cmd --reload`

* Probar la configuración:

En el Servidor:

![enservidor](https://github.com/user-attachments/assets/701c6484-8f5f-4e1f-9088-613278e45d32)

Subdominio:

![SUBBB](https://github.com/user-attachments/assets/8d35b590-09a7-407f-957e-1e8cad431a72)


WINDOWS → CLIENTE

Otro dispositivo dentro de la misma RED:


![mred](https://github.com/user-attachments/assets/c7c77162-047d-465f-a30b-6a99393d202e)

Conexión con el servidor:


![conexionservidor](https://github.com/user-attachments/assets/fee40777-3c10-414a-8f53-dd306611125b)

CMD → Windows → Cliente

Conexión Servidor:


![ns1](https://github.com/user-attachments/assets/bec4c1c2-35c6-49ed-80a6-9d8cebb2951d)

Conexión Sub_Dominio:


![ns2](https://github.com/user-attachments/assets/f341b82d-7685-4c9c-8624-3da3c463e487)
