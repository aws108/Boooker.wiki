## Django en producción

Para subir todo el proyecto al servidor, lo primero que hay que hacer es instalar todo aquello que necesitamos para que funcione, pero antes de todo, instalaremos el virtualenv. Dentro de esta maquina virtual instalaremos todo.

_sudo pip install virtualenv_

También habrá que instalar python, ya que django funciona con este lenguaje:

_sudo apt-get install python-pip apache2 libapache2-mod-wsgi_


Ya podemos descargar el proyecto en el servidor. Nosotros para ello, hemos subido el proyecto al github y lo hemos clonado en el server.

_sudo git clone https://github.com/aws108/Boooker.git_

Entramos en nuestro proyecto y creamos nuestro directorio virtualenv:

_virtualenv myprojectenv_

Entramos dentro:

_source myprojectenv/bin/activate_

Y ahora instalamos lo que necesitamos para que funcione nuestro proyecto

_· sudo pip install django-bootstrap3_

_· sudo pip install django-richtextfield_

_· sudo pip install django-ckeditor_

_· pip install django_

_· sudo pip install django-star-ratings_

_· sudo pip install social-auth-app-django_

_· sudo pip install python-social-auth_

Una vez hayamos hecho esto, ya podemos poner a punto las migraciones y crear un superuser:

_sudo python manage.py makemigrations_

_sudo python manage.py migrate_

_sudo python manage.py migrate_

Django a la hora de ponerlo en producción no puede servir imagenes. Para que pueda usar nuestras imagenes debemos hacer lo siguiente. Recordemos que para que django use imagenes debemos tenerlas guardadas en la carpeta static.

_sudo python manage.py collectstatic_

Necesitamos modificar nuestro archivo apache para indicarle la carpeta donde estarán las imagenes estáticas

_sudo nano /etc/apache2/sites-enabled/marc-solacom2.conf_

</Directory>
        Alias /static /ubuntu/Boooker/mysite/static/static-only
        <Directory /ubuntu/Boooker/mysite/static>
                Require all granted
</Directory>

Aquí mismo, para que nuestra web sea segura mediante https le indicaremos que debe pasar por el puesto 443

· Para el uso de https: <VirtualHost *:443>

· Directorio principal donde está alojado nuestro archivo wsgi o Web Server Gateway Interface, que es una especificación para la interfaz universal que hay entre el servidor web y los frameworks de python, como Django.  

_<Directory /ubuntu/Boooker/mysite/mysite>_
     _<Files wsgi.py>_
          _Require all granted_
     _</Files>_
_</Directory>_

        _WSGIDaemonProcess Boooker python-path=/ubuntu/Boooker/mysite python-home=/ubuntu/Boooker/mysite/myprojectenv_
        _WSGIProcessGroup Boooker_
        _WSGIScriptAlias / /ubuntu/Boooker/mysite/mysite/wsgi.py_

Luego incluimos todas las especificaciones que se requieren para hacer de Booker un sitio seguro mediante https

       _ DocumentRoot /var/www/html_
        _ServerName www.marc-sola.com_
        _SSLEngine on_
        _SSLCertificateFile /home/ubuntu/KeyHttps/ApacheServer/2_www.marc-sola.com.crt_
        _SSLCertificateKeyFile /home/ubuntu/KeyHttps/msola.key_
        _SSLCertificateChainFile /home/ubuntu/KeyHttps/ApacheServer/1_root_bundle.crt_

A partir de aquí nos hemos ido encontrando problemas con los permisos

sudo chmod 775 db.sqlite3
sudo chmod 775 mysite
sudo chown :www-data mysite
sudo chmod -R 775 static
sudo chown -R :www-data static

Ya podremos entrar en nuestar web. No obstante, nuestra web tiene un problema, no se ven las imágenes. Esto es porque el servidor no tiene un software apropiado para visualizar las imágenes. Para ello instalaremos Pillow e Image.

_pip install image_
_pip install Pillow_

Gracias a este software podremos ver las imagenes que contiene nuestra web.

Otro problema que nos encontramos después es cómo enviar un archivo de imagen a través de la web. Para ello existe un software llamado ImageMagik:

_sudo apt-get install libmagickwand-dev_

Ya no tendremos problemas con los formatos de imagen o con los archivos de imagen

## HTTPS
Como se puede ver arriba, la configuración https está hecha al momento en el que se ha ido haciendo la puesta a punto de Django.
Para obtener un certificado ssl debemos ir a https://www.startcomca.com/
Obtener un certificado SSL no nos ha servido de nada porque el certificado no funciona por problemas de confianza. Firefox bloquea cualquier intento de entrar a la web y Chrome te deja pasar bajo la responsabilidad del usuario, advirtiendote de que no es un lugar seguro

![](https://cloud.githubusercontent.com/assets/19407092/26528417/f52619c0-43ab-11e7-8ae1-c18f3054a331.png) 