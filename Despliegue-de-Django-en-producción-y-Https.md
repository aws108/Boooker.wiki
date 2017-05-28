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

Para configurar nuestro servidor hay que ir a configurar el apache2 e inscribir una serie de código:

_sudo nano /etc/apache2/sites-enabled/marc-solacom2.conf_

