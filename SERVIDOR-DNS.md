### SERVIDOR DNS

**INTRODUCCIÓN:**

El examen práctico está basado en la configuración e implementación de servicios en un entorno realista. En esta evaluación, trabajaremos en parejas para desplegar y administrar un servidor en CentOS, donde configuraremos un servicio DNS para un dominio local, asegurándonos de que funcione correctamente con una página web mediante Apache.  

Además, implementaremos un servidor de correo electrónico, realizando pruebas de envío y recepción entre clientes, incluyendo la creación de nuevas cuentas y el acceso desde dispositivos móviles. También administraremos el servidor de forma remota utilizando SSH a través de herramientas como MobaXterm. Este examen nos permitirá consolidar nuestras habilidades en administración de servidores y en la implementación de soluciones tecnológicas aplicables a un entorno profesional.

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


`sudo systemctl enable --now named`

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
