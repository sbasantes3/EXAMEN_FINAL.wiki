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

![arch](https://github.com/user-attachments/assets/f7412393-7a8a-4464-a3f5-ab8413ad3a38)


* Después de haber editado el editado el archivo, ejecutar el siguiente comando:

`sudo systemctl restart NetworkManager`

* Editar el archivo /etc/NetworkManager/NetworkManager.conf:

`sudo nano /etc/NetworkManager/NetworkManager.conf`

* Contenido que debería tener el archivo:

`[main]`

`dns=none`

* Después de haber editado el editado el archivo, ejecutar el siguiente comando:

`sudo systemctl restart NetworkManager`

* Editar el archivo /etc/resolv.conf:

`sudo nano /etc/resolv.conf`

![resolv conf](https://github.com/user-attachments/assets/1b789b20-d64e-4ca6-a45e-2539b642d6bd)

* Después de haber editado el editado el archivo /etc/resolv.conf:

`sudo systemctl restart NetworkManager`

* Editar el archivo /etc/nsswitch.conf:

`sudo nano /etc/nsswitch.conf`

Contenido que debería tener el archivo:

![arch2](https://github.com/user-attachments/assets/86db110f-2802-4a42-a68e-e49fee5c1e2e)

* Después de haber editado el editado el archivo /etc/nsswitch.conf:

`sudo systemctl restart NetworkManager`


* Editar el archivo principal de configuración:

`sudo nano /etc/named.conf`



* Modificando las siguientes líneas para permitir consultas de red local:


![2do](https://github.com/user-attachments/assets/26342048-6b58-48fe-95cf-ebf9899c77e3)

![22](https://github.com/user-attachments/assets/78324e19-e07a-4e5b-9271-84d75361da81)
  

* Crear y editar el archivo /var/named/db.10.168.192:


![3ero](https://github.com/user-attachments/assets/a1fb0636-886c-4e70-bba4-347a583ffbe1)


Después de haber editado el editado el archivo /var/named/db.

* Crear el archivo de Dominio

`sudo nano /var/named/es-operativos.com.zone`

* Crear Dominio:

Y asignar ip´s para subdominios:


![1ero](https://github.com/user-attachments/assets/bdb5d638-f156-4504-adbe-ba12d4f0b93e)


* Crear el archivo y editar el archivo /var/named/db.sistemasnida.es:


`sudo nano /var/named/db.sistemasnida.es`

* Contenido que debería tener el archivo:


![arch3](https://github.com/user-attachments/assets/cc957da5-cad5-45c3-b567-cf63fea8fed0)


* Después de haber editado el editado el archivo /var/named/db.sistemasnida.es ejecutar:


`sudo systemctl restart named`


* Editar el archivo /var/named/db.20.168.192:


`sudo systemctl restart named`


![3ero](https://github.com/user-attachments/assets/be55b985-fdea-4279-b263-f9e952541685)


* Después de haber editado el editado el archivo /var/named/db.20.168.192 ejecutar:


`sudo systemctl restart named`




