**OBJETIVO:**

Garantizar que los clientes pudieran acceder a la interfaz web del servidor, gestionar su correo electrónico, enviar y recibir mensajes de manera eficiente y organizada. Además, se validó la interoperabilidad con distintos clientes de correo, asegurando la correcta entrega y recepción de emails dentro del dominio configurado.


**INTRODUCCIÓN:**

En este informe se detalla la implementación y configuración de un servidor de correo utilizando Postfix como servidor de envío (SMTP), Dovecot para la gestión de correos entrantes (IMAP/POP3) y Thunderbird junto con Gmail como clientes de correo. La configuración se realizó sobre un dominio propio previamente establecido, permitiendo la creación y administración de múltiples usuarios con sus respectivos permisos.

**DESARROLLO:**

* Instalar todos los paquetes para el servidor Postfix:

`sudo dnf install postfix`

* Dentro del directorio /etc/postfix/

Haremos una copia del archivo de configuración

`cd /etc/postfix/  → sudo cp main.cf main.cf.COPIA`

* Ahora configuramos el archivo de postfix manualmente:
`sudo nano /etc/postfix/main.cf`


Añadir y editar las siguientes líneas:

`myhostname= ns1.finalso.com`

`mydomain= finalso.com`







* Iniciar, habilitar inicio automático, reiniciar y ver el estado del servidor Postfix:

`sudo systemctl start postfix`

`sudo systemctl enable postfix`

`sudo systemctl restart postfix`

`sudo systemctl status postfix`

* Configurar el firewall de la máquina virtual para permitir el tráfico del servidor Postfix:

`sudo firewall-cmd --permanent --add-service=smtp`

`sudo firewall-cmd --reload`

* Editar el archivo /etc/postfix/main.cf:

`sudo nano /etc/postfix/main.cf`

Contenido que debería tener el archivo /etc/postfix/main.cf:

``smtpd_tls_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem``

``smtpd_tls_key_file=/etc/ssl/private/ssl-cert-snakeoil.key``

``smtpd_use_tls=yes``

``smtpd_tls_session_cache_database = btree:${data_directory}/smtpd_scache``

``smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache``

``smtpd_relay_restrictions = permit_mynetworks permit_sasl_authenticated defer_unauth_destination``

``myhostname = correo.sistemasnida.es``

``myorigin = /etc/mailname``

``mydestination = $myhostname, sistemasnida.es, localhost.localdomain, localhost``

``relayhost =``

``mynetworks = 192.168.18.0/24, 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128``

``mailbox_size_limit = 0``

``recipient_delimiter = +``

``inet_interfaces = all``

``inet_protocols = all``

Reiniciar el servidor Postfix:

`sudo systemctl restart postfix`

* Instalar todos los paquetes para levantar el servidor Dovecot:

`sudo dnf install dovecot`

* Iniciar, habilitar inicio automático, reiniciar y ver el estado del servidor Dovecot:

`sudo systemctl start dovecot`

`sudo systemctl enable dovecot`

`sudo systemctl restart dovecot`

`sudo systemctl status dovecot`

* Configurar el firewall de la máquina virtual para permitir el tráfico del servidor Dovecot:

`sudo firewall-cmd --permanent --add-service=imap`

`sudo firewall-cmd --reload`

* Editar el archivo /etc/dovecot/dovecot.conf:

`sudo nano /etc/dovecot/dovecot.conf`

`Instalar todos los paquetes para instalar el servicio Thunderbird - Gmail:`

`sudo dnf install thunderbird`
