**Log in Facebook**

Para ello hemos usado el virtualenv:
 
Primero dentro del proyecto Django escribimos los siguientes comandos:

sudo pip install social-auth-app-django |
sudo pip install python-social-auth

Éste último comando es la librería, que además contiene los permisos y permite iniciar sesión con Facebook.
En las setting de nuestro proyecto hay que indicar que nuestra aplicación va a contener esta app de redes sociales.

Una vez hecho, se debe migrar, lo que hará que nos aparezca en el panel de administración el apartado Python Social Auth.
Para habilitar el Log In del Facebook, hay que registrar la app en developers.facebook.com

En la pagina https://developers.facebook.com/ hay que darle al botón “Entrar” para iniciar sesión como si de una cuenta personal de Facebook se tratase. Dentro del panel de control se obtienen el AppId y el AppSecret. En el panel de control también: Settings/Advanced, se deben configurar las URL para que facebook se redirija  una vez que haya concluido con el proceso de autenticación.

La Url que nosotros hemos puesto es la 127.0.0.1:8000.
En el settings.py tenemos que agregar una nueva variable que le especifica a Django cuáles serán los servicios que usará para autenticar usuarios. Esta es AUTHENTICATION_BACKENDS.

En el settings.py tenemos que agregar las llaves que Facebook nos dio con sus respectivas variables y una variable que le indique a python-social-auth cual será la URL a la que se redirigirá la petición una vez que el proceso de autenticación haya concluido exitosamente. 
Este código es:
 
SOCIAL_AUTH_FACEBOOK_KEY

SOCIAL_AUTH_FACEBOOK_SECRET

SOCIAL_AUTH_LOGIN_REDIRECT_URL

Una vez tenemos indicado estos elementos, deberemos modificar las URL’s para que tengamos nuestro link de Iniciar sesión, cerrar sesión. Además en la Home.html se crea un panel en la parte superior derecha con el nombre de usuario logueado y la opción de cerrar sesión.
Tenemos una pequeña incidencia con el log in, ya que, queda registrada la entrada a la pagina vía Facebook, pero ni la url ni nada indica que un usuario con nombre esté dentro de Booker.

**Log in de usuarios**

Los usuarios que no quieran iniciar sesión a través de Facebook, podrán registrarse por medio de un log in ordinario mediante un nombre y una contraseña.

![](https://cloud.githubusercontent.com/assets/19407082/26503963/0bf8b67c-4243-11e7-9563-ee9a07fbfa3e.png)

Tecnología usada para la creación del log in:
sudo pip install django-registration

**Log out**

El usuario que decida salir, siempre podrá volver a entrar

![](https://cloud.githubusercontent.com/assets/19407082/26504032/47e9e9ee-4243-11e7-8d6c-c5a7c6f7a403.png)

**Bootstrap**

Para el diseño de Booker se ha usado la tecnología bootstrap aplicable a Django. Para ello se ha debido instalar boostrap de la siguiente manera:

sudo pip install django-bootstrap3

Una vez instalado Boostrap, en las paginas de los templates se va añadiendo el siguiente código:

{% load bootstrap3 %}

{% bootstrap_css %}

{% bootstrap_javascript %}

{% bootstrap_messages %}

De esta manera, podemos aplicar las pertinentes clases de bootstrap, así como css o cualquier elemento javascript.

**La web responsive**

Booker debía ser responsive, ya que dispone de usuarios que pueden usar diferentes formatos para leer una publicación, por lo que se debe poder leer en móvil, tablet u ordenador. 
Desde la pagina de entrada hasta la lectura de una publicación pasan por un formato responsive.

**Navegación**

La navegación debía ser simple y directa, y eso es lo que se ha conseguido. Una pagina totalmente gráfica, sencilla e intuitiva.