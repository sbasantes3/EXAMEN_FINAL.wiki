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

`myhostname = ns1.finalso.com`

`mydomain = finalso.com`

`myorigin? = $myhostname`

`inet_interfaces = all`

`inet_protocols = ipv4`

`mydestination = $myhostname, localhost.$mydomain, localhost, mydomain`

`mynetworks = 192.168.20.1/24`

`home_mailbox = Maildir/`

`smtpd_banner = $myhostname ESMTP`

`smtp_tls_security_level = may`

`meta_directory = /etc/postfix`

`shlib_directory = /usr/lib64/postfix`

`disable_vrfy_command = yes`


`smtpd_helo_required = yes`

`message_size_limit = 10240000`

`smtpd_sasl_type = dovecot`

`smtpd_sasl_path = private/auth`

`smtpd_sasl_auth_enable = yes`

`smtpd_sasl_security_options = noanonymus`

`smtpd_sasl_local_domain = $myhostname`

`smtpd_recipient_restriccions = permit_mynetworks,permit_auth_destination, permit-sasl_authentics`



* Reiniciamos el archivo named:

`sudo systemctl restart named`

* Asignamos el postfix al firewall:


`sudo systemctl enable –now postfix`

`sudo firewall-cmd –add-service=smtp`

`sudo firewall-cmd –runtime-to-permanent`

**CONFIGURACIÓN DEL SERVIDOR POSTFIX**

`sudo dnf -y install dovecot`

Dentro del directorio /etc/dovecot

* Haremos una copia del archivo de configuración

`cd /etc/dovecot  → sudo cp dovecot.conf dovecot.conf.COPIA`


Ahora configuramos el archivo de dovecot manualmente:

* Añadimos y editamos las siguientes líneas

`sudo nano /etc/dovecot/dovecot.conf`

![dovectp conf](https://github.com/user-attachments/assets/f9d9b1f2-ad0c-430d-b2ae-c4d5e1284501)


Dentro del directorio  /etc/dovecot/confd

* Añadimos y editamos las siguientes líneas:

`sudo nano 10-auth.conf`

![auth1](https://github.com/user-attachments/assets/aa180f7a-4889-4b45-87c9-058ee5f6ebbe)


![auth2](https://github.com/user-attachments/assets/90d43a1f-2850-45a5-9398-19c7a1f40922)


Dentro del directorio  /etc/dovecot/confd

* Añadimos y editamos las siguientes líneas:

`sudo nano 10-mail.conf`


![33](https://github.com/user-attachments/assets/f11e239b-7905-4e6d-893e-d9c0e8bcc8f6)


Dentro del directorio  /etc/dovecot/confd

* Añadimos y editamos las siguientes líneas:

`sudo nano 10-master.conf`

![master](https://github.com/user-attachments/assets/ed445337-1ac4-4de8-9952-21d61a78240c)

Dentro del directorio  /etc/dovecot/confd

* Añadimos y editamos las siguientes líneas:

`sudo nano 10-ssl.conf`


![SSL](https://github.com/user-attachments/assets/00b8dbf3-ad8c-41b9-8732-d4c29a6f2f92)

* Revisamos el buen funcionamiento del firewall

`sudo systemctl status firewalld`


* Habilitamos Dovecot

`sudo systemctl enable --now dovecot`

`sudo systemctl status dovecot`


* Añadimos el servicio pop3 y imap

`sudo firewall-cmd --add-service=pop3 --permanent`

`sudo firewall-cmd --add-service=imap --permanent`

`sudo firewall-cmd --runtime-to-permanent`


**CONFIGURACIÓN DEL SERVICIO S-NAIL**

* Instalamos el paquete:

`sudo dnf -y install s-nail`

* Dentro del directorio /etc crearemos un nuevo directorio, y un archivo cd/etc

`sudo mkdir -p /etc/profile.c`

`sudo chmod 755 /etc/profile.c`

`echo 'export MAIL=$HOME/Maildir' | sudo tee /etc/profile.c/Mail.sh > /dev/null`

`cat /etc/profile.c/Mail.sh`

* Creamos cuentas de usuario

`sudo useradd -m compras + sudo passwd compras`}

**Usuario: compras**

**Contraseña: compras**

`sudo useradd -m ventas + sudo passwd ventas`

**Usuario: ventas**

**Contraseña: ventas**

* Verificamos con:

ls -l /home/

![users](https://github.com/user-attachments/assets/6318c94f-ebdb-46e8-8d69-5e3bb06d81d7)

* Entramos a los usuarios creados, y enviamos correos

`su compras `

`mail [ventas@finalso.com](mailto:ventas@finalso.com)`

`Agregamos un asunto: “””””””””`

* Agregamos texto

Control + D

`yes`


Verificamos la llegada de los correos:

`cd /home/ventas/Maildir/new`

`ls`

![ls](https://github.com/user-attachments/assets/cdc00b4a-c2f4-4633-a7e6-426761b69072)

Abrir archivo:

`cat “nombre del archivo”`

![cat](https://github.com/user-attachments/assets/db7a5b4f-ed93-4f29-b090-f36b3acbb3fe)


**CONFIGURACIÓN PARA LA INTERFAZ DE THUNDERBIRD**

* Instalamos para el Cliente

`sudo dnf install thunderbird -y `
ABRIR:

 `thunderbird`

* Añadimos nuestras credenciales + Continuar:


![CREDE](https://github.com/user-attachments/assets/454d2afc-565c-4027-aae2-e700100476c9)

* Añadimos la cuenta de correo:

![cuentacorreo](https://github.com/user-attachments/assets/0a21681e-f927-45e8-9ff5-ba0743fdc2fb)

Una vez agregados, enviaremos correos de pruebas con los apellidos:

![pru1](https://github.com/user-attachments/assets/ebae1165-34e5-4830-82ff-0e9de92ccf75)


![pru2](https://github.com/user-attachments/assets/084adb04-c634-4ddc-aa80-375c07d2cf12)


![pru3](https://github.com/user-attachments/assets/fc6413b2-689f-4e37-b603-e959147a2aad)


![pru4](https://github.com/user-attachments/assets/6577cf33-5cff-47dc-8279-fc547b5c6725)




