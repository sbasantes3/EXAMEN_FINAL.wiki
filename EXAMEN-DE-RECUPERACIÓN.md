### SERVIDOR DNS Y CORREO

**INTRODUCCIÓN:**

El examen práctico está basado en la configuración e implementación de servicios en un entorno realista. En esta evaluación, trabajaremos en parejas para desplegar y administrar un servidor en CentOS, donde configuraremos un servicio DNS para un dominio local, asegurándonos de que funcione correctamente con una página web mediante Apache.  

Además, implementaremos un servidor de correo electrónico, realizando pruebas de envío y recepción entre clientes, incluyendo la creación de nuevas cuentas y el acceso desde dispositivos móviles. También administraremos el servidor de forma remota utilizando SSH a través de herramientas como MobaXterm. Este examen nos permitirá consolidar nuestras habilidades en administración de servidores y en la implementación de soluciones tecnológicas aplicables a un entorno profesional.

**DESARROLLO:**

Para la realización del examen práctico de recuperación, seguimos una serie de pasos organizados para implementar correctamente los servicios solicitados en un servidor CentOS. A continuación, detallamos el proceso llevado a cabo en cada etapa:

**1. Preparación del Entorno.**

Instalamos y configuramos una máquina virtual con CentOS para simular un servidor.

Verificamos la conectividad de red y asignamos una dirección IP estática al servidor.


![ipservidor](https://github.com/user-attachments/assets/f8873163-8591-4fc9-bed8-2fdb090a0c0f)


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


![named-conf](https://github.com/user-attachments/assets/d0a3b5a0-be82-4abc-8603-8e15e005110a)

* Crear el archivo de Dominio

`sudo nano /var/named/es-operativos.com.zone`

* Crear Dominio:

Y asignar ip´s para subdominios:



![config-1](https://github.com/user-attachments/assets/3e593500-c946-47c1-b503-0d596717cfda)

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

En el servidor:


![dig1](https://github.com/user-attachments/assets/156acfaa-c2e4-4f58-9390-fd6137742529)

![dig2](https://github.com/user-attachments/assets/ccdee3b6-0a73-44a0-ad0d-9c6653e07b1f)

WINDOWS → CLIENTE

Otro dispositivo dentro de la misma RED:


![mismared](https://github.com/user-attachments/assets/18a19bd0-2160-42f2-99f3-61af3188fbf9)

Conexión con el servidor:


![conexionservidor](https://github.com/user-attachments/assets/fee40777-3c10-414a-8f53-dd306611125b)

CMD → Windows → Cliente

Conexión Servidor:


![ns1](https://github.com/user-attachments/assets/bec4c1c2-35c6-49ed-80a6-9d8cebb2951d)

Conexión Sub_Dominio:


![ns2](https://github.com/user-attachments/assets/f341b82d-7685-4c9c-8624-3da3c463e487)
