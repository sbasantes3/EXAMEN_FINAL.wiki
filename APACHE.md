**OBJETIVO:**

Proporcionar un servidor web funcional dentro del entorno configurado en CentOS. Su implementación permitirá acceder a una página web utilizando un dominio local en lugar de una dirección IP, validando así el correcto funcionamiento del DNS.

**INTRODUCCIÓN:**

Apache es uno de los servidores web más utilizados en el mundo y se caracteriza por su estabilidad, flexibilidad y compatibilidad con múltiples sistemas operativos. En este examen práctico, su instalación y configuración busca asociarlo a un dominio local, se verifica que el DNS resuelve correctamente el nombre de dominio.


**DESARROLLO:**


* Instalar:

`sudo dnf install httpd -y`

* Iniciar:

`sudo systemctl start httpd`

`sudo systemctl enable httpd`

`sudo systemctl status httpd`

**CONFIGURACIÓN APACHE**

* Entrar al directorio del servidor:

`cd /var/www/html`

* Dentro de este directorio crearemos un archivo de configuración:


`sudo touch index.html`


![index](https://github.com/user-attachments/assets/f9deecd9-73f8-4f4f-8629-15661682031d)


Entrar a editarlo y agregamos las siguientes líneas:

`sudo nano index.html`

![prueba](https://github.com/user-attachments/assets/fa51a57e-a1b6-45f5-8959-a10b79885e8d)


* Habilitamos el firewall y el puerto

`sudo firewall-cmd --add-port=80/tcp --permanent`

`sudo firewall-cmd --add-port=8080/tcp --permanent`

`sudo firewall-cmd --add-port=443/tcp --permanent`

* Recargamos el firewall, y listamos los puertos:

`sudo firewall-cmd --reload`

`sudo firewall-cmd --list-ports`

* Reiniciamos los servicios, y en el navegador buscaremos nuestro dominio:

`sudo systemctl restart named`

`sudo systemctl restart dhcpd`

`sudo systemctl restart httpd`


![fin](https://github.com/user-attachments/assets/3bda2bdc-863e-4e64-bb6c-274066c3170f)


