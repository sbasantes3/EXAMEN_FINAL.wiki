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

**3. Configurar el firewall de la máquina virtual para permitir el tráfico del servidor DNS:**

`sudo firewall-cmd --add-service=dns --permanent`

`sudo firewall-cmd --reload`

**4. Editar el archivo /etc/sysconfig/network-scripts/ifcfg-enp0s3:**

`sudo nano /etc/sysconfig/network-scripts/ifcfg-enp0s3`

* Contenido que debería tener el archivo /etc/sysconfig/network-scripts/ifcfg-enp0s3:

![arch](https://github.com/user-attachments/assets/f7412393-7a8a-4464-a3f5-ab8413ad3a38)


* Después de haber editado el editado el archivo, ejecutar el siguiente comando:

`sudo systemctl restart NetworkManager`

**5. Editar el archivo /etc/NetworkManager/NetworkManager.conf:**

`sudo nano /etc/NetworkManager/NetworkManager.conf`

* Contenido que debería tener el archivo:

`[main]`

`dns=none`

* Después de haber editado el editado el archivo, ejecutar el siguiente comando:

`sudo systemctl restart NetworkManager`

**6. Editar el archivo /etc/resolv.conf:**

`sudo nano /etc/resolv.conf`

![resolv conf](https://github.com/user-attachments/assets/1b789b20-d64e-4ca6-a45e-2539b642d6bd)

* Después de haber editado el editado el archivo /etc/resolv.conf:

`sudo systemctl restart NetworkManager`

**7. Editar el archivo /etc/nsswitch.conf:**

`sudo nano /etc/nsswitch.conf`

Contenido que debería tener el archivo:

![arch2](https://github.com/user-attachments/assets/86db110f-2802-4a42-a68e-e49fee5c1e2e)

* Después de haber editado el editado el archivo /etc/nsswitch.conf:

`sudo systemctl restart NetworkManager`


**8. Editar el archivo principal de configuración:**

`sudo nano /etc/named.conf`



* Modificando las siguientes líneas para permitir consultas de red local:


![2do](https://github.com/user-attachments/assets/26342048-6b58-48fe-95cf-ebf9899c77e3)

![22](https://github.com/user-attachments/assets/78324e19-e07a-4e5b-9271-84d75361da81)


* Después de haber editado el editado el archivo /etc/named.conf, ejecutar:

`sudo systemctl restart named`
  
**9. Crear y editar el archivo /var/named/db.finalso:**

sudo nano /var/named/db.finalso.com


* Contenido que debería tener el archivo:


![arch3](https://github.com/user-attachments/assets/cc957da5-cad5-45c3-b567-cf63fea8fed0)


* Después de haber editado el editado el archivo /var/named/db.finalso.com, ejecutar:


`sudo systemctl restart named`


**10. Crear el archivo y editar el archivo /var/named/db.20.168.192:**


`sudo nano /var/named/db.20.168.192`


* Contenido que debería tener el archivo:


![arch3](https://github.com/user-attachments/assets/cc957da5-cad5-45c3-b567-cf63fea8fed0)


* Después de haber editado el editado el archivo /var/named/db.20.168.192, ejecutar:


`sudo systemctl restart named`

Después, de haber hecho todas estas configuraciones nuestro servicio de DNS estará funcionando correctamente.

**10.Para probar la funcionalidad del servidor BIND9 haremos las siguientes pruebas de funcionalidad:**

* Ver el estado del servidor BIND9:


![estado](https://github.com/user-attachments/assets/263bd4b5-60a4-419f-a43e-2614a08fdaab)

* Prueba en el mismo SERVIDOR:

![enservidor](https://github.com/user-attachments/assets/c61f59f1-2b15-4c34-9b86-858bda98c0ae)


* Prueba en el mismo servidor con el SUBDOMINIO:

![servidorsubdominio](https://github.com/user-attachments/assets/d5fa55d1-355e-427b-a48b-7720a2c00417)

WINDOWS → CLIENTE

* Otro dispositivo dentro de la misma RED:


![OTRORED](https://github.com/user-attachments/assets/65d26ed2-ddc5-4a18-ad6b-3ac254d85310)

Conexión con el servidor:


![PINGSERVIDOR](https://github.com/user-attachments/assets/4c8c6a58-f525-4ce1-9cfe-c85b79750221)

CMD → Windows → Cliente

* Conexión Servidor:


![NS](https://github.com/user-attachments/assets/a1cb1949-7771-4d47-a9f1-b110b52e8929)


* Conexión SubDominio:

![sub](https://github.com/user-attachments/assets/0f350d67-377b-454a-89df-567c0a4e414a)

