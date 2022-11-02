LAMP es el acrónimo de Linux, Apache, MariaDB y PHP.

Versiones que se instalarán:

    Apache/2.4.46
    MariaDB 10.5.9
    PHP 8.0.2
    phpMyAdmin 5.1.0

1.- Actualizar el sistema

    sudo pacman -Syyu

2.- Instalación y configuración de Apache

Comando para instalar apache:

    sudo pacman -S apache

Editamos el siguiente archivo: /etc/httpd/conf/httpd.conf

    sudo nano /etc/httpd/conf/httpd.conf

Buscamos y comentamos la siguiente línea si no está:

    # LoadModule unique_id_module modules/mod_unique_id.so

Habilitamos el servicio de Apache para que se inicie en el arranque:

    sudo systemctl enable httpd

Reiniciamos el servicio:

    sudo systemctl restart httpd

Podemos ver si Apache se está ejecutando correctamente:

    sudo systemctl status httpd

Creamos una página web de prueba:

    sudo nano /srv/http/index.html

Para probar si esta funcionando correctamente podemos escribir en el navegador:

    http://localhost/

3.- Instalación y configuración de MariaDB

Comando para instalar MariaDB:

    sudo pacman -S mysql

Debemos inicializar el directorio de datos MariaDB antes de iniciar el servicio. Para hacerlo, ejecutamos:

    sudo mysql_install_db --user=mysql --basedir=/usr --datadir=/var/lib/mysql

Ahora habilitamos el servicio:

    sudo systemctl enable mysqld

Ahora inicializamos el servicio:

    sudo systemctl start mysqld

Podemos verificar que MariaDB se está ejecutando:

    sudo systemctl status mysqld

Configurar la contraseña de usuario raíz de MySQL / MariaDB

    sudo mysql_secure_installation

4.- Instalación y configuración de PHP

Ejecutamos el siguiente comando para instalar PHP:

    sudo pacman -S php php-apache

Ahora vamos a editar el archivo: /etc/httpd/conf/httpd.conf .

    sudo nano /etc/httpd/conf/httpd.conf

Buscamos la siguiente línea y la comentamos:

    #LoadModule mpm_event_module modules/mod_mpm_event.so

Descomentamos o agregamos esta linea:

    LoadModule mpm_prefork_module modules/mod_mpm_prefork.so

Agregamos las siguientes líneas en la parte inferior:

    LoadModule php_module modules/libphp.so AddHandler php-script php Include conf/extra/php_module.conf

Guardamos y cerramos el archivo.

Probamos que PHP este funcionando creando el siguiente archivo:

    sudo nano /srv/http/test.php

Reiniciamos el servicio de apache:

    sudo systemctl restart httpd

5.- Instalación y configuración de phpMyAdmin

Para instalar phpMyAdmin usamos el siguiente comando:

    sudo pacman -S phpmyadmin

Despues editamos el archivo: php.ini

    sudo nano /etc/php/php.ini

Nos aseguramos que las siguientes líneas no estén comentadas.

    extension=bz2 extension=mysqli

Guardamos y cerramos el archivo.

Creamos un archivo de configuración para phpMyAdmin:

    sudo nano /etc/httpd/conf/extra/phpmyadmin.conf

Agregamos las siguientes líneas:

    Alias /phpmyadmin "/usr/share/webapps/phpMyAdmin" <Directory "/usr/share/webapps/phpMyAdmin"> DirectoryIndex index.php AllowOverride All Options FollowSymlinks Require all granted

Guardamos y cerramos el archivo.

Luego, abrimos el archivo de configuración de Apache:

    sudo nano /etc/httpd/conf/httpd.conf

Agregamos la siguiente línea:

    Include conf/extra/phpmyadmin.conf

Guardamos y cerramos el archivo.

Reiniciamos Apache nuevamente:

    sudo systemctl restart httpd

Probamos phpMyAdmin:

    http://localhost/phpmyadmin.