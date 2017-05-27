**Bootstrap**

Para el diseño de Booker se ha usado la tecnología bootstrap aplicable a Django. Para ello se ha debido instalar boostrap de la siguiente manera:

sudo pip install django-bootstrap3

Una vez instalado Boostrap, en las paginas de los templates se va añadiendo el siguiente código:

{% load bootstrap3 %}

{% bootstrap_css %}

{% bootstrap_javascript %}

{% bootstrap_messages %}

De esta manera, podemos aplicar las pertinentes clases de bootstrap, así como css o cualquier elemento javascript.

