**Puntuación mediante estrellas**

Puntuación mediante estrellas (django-star-ratings)

Url del repositorio Git Hub: https://github.com/wildfish/django-star-ratings
Mediante la instalación pip install django-star-ratings y una posterior migración, se consigue obtener la línea de estrellas de puntuación. Tan sólo un usuario logueado podrá votar.

![](https://cloud.githubusercontent.com/assets/19407082/26504591/81aa63be-4245-11e7-877d-3c63de8aa23d.png)

Se mide el promedio de votaciones (Average), las veces que se ha votado (Rating Count) y la puntuación que le he dado (You Rated) que, en este caso, al libro de la izquierda del todo le he marcado 4 estrellas, mientras que el libro de la derecha no lo he valorado aún. 

En el caso de que el usuario haya votado por primera vez 5 estrellas y más tarde se retracte bajándole la puntuación, el campo “You rated” se modifica, pero no aumentan las veces que se ha votado y además también en el instante se modifica el promedio, subiendo o bajando según lo puntuado.

