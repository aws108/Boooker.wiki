**Lineas de futuro**

En un futuro la página podría mejorar su aspecto visual, se podrían incluir elementos necesarios como la creación de un panel de control para el usuario, que el usuario pudiera hacer comentarios, que el usuario pudiera buscar un libro en la web y que los capítulos que edite, se convirtieran en formato epub o pdf.

**Incidencias**

No hemos podido crear un “visualizador” de libros como queríamos, y que se pudieran pasar las páginas capítulo a capítulo. Otro grabe problema ha sido toparse con el problema de las versiones de Django, por lo que no hemos podido incluir en el proyecto un cuadro de comentarios ni un buscador adecuado. Otra posible incidencia, ha sido el poder visualizar capítulos independientes.
En resumidas cuentas, gracias al proyecto hemos podido aprender más y mejor Django, ya que con el tutorial que usamos en clase, apenas entendíamos su funcionamiento.

**Licencias y derechos de autor**

Este proyecto se aprovecha del uso de publicaciones de dominio público y de todo autor que prefiera publicar su obra sin ánimo de lucro con el fin que prefiera: divulgación, hobby, etc.

Booker se reserva el derecho a eliminar cualquier publicación que no se ajuste a las normativas publicadas en la página FAQ, dónde se explica detalladamente cuáles son los pasos a seguir para poder publicar una obra o cualquier texto divulgativo. Booker reserva el derecho de autoría todo usuario registrado que envíe una obra.

Las licencias que puede proporcionar Booker para proteger al usuario o autor son las propias de Creative Commons:

_Atribución(BY)_:
El beneficiario de la licencia tiene el derecho de copiar, distribuir, exhibir y representar la obra y hacer obras derivadas siempre y cuando reconozca y cite la obra de la forma especificada por el autor o el licenciante.

_No Comercial(NC)_:
El beneficiario de la licencia tiene el derecho de copiar, distribuir, exhibir y representar la obra y hacer obras derivadas para fines no comerciales.

_No Derivadas(ND)_:
El beneficiario de la licencia solamente tiene el derecho de copiar, distribuir, exhibir y representar copias literales de la obra y no tiene el derecho de producir obras derivadas.

_Compartir Igual(SA)_:
El beneficiario de la licencia tiene el derecho de distribuir obras derivadas bajo una licencia idéntica a la licencia que regula la obra original.

Y estas son sus seis posibles combinaciones:

	Atribución			        (CC BY)		
	Atribución-CompartirIgual		(CC BY-SA)		 
	Atribución-NoDerivadas			(CC BY-ND)		 
	Atribución-NoComercial			(CC BY-NC)		 
	Atribución-NoComercial-CompartirIgual	(CC BY-NC-SA)	  
	Atribución-NoComercial-NoDerivadas	(CC BY-NC-ND)	  

**Funcionamiento y almacenamiento en la base de datos**

Los principales elementos de la base de datos son los siguientes:

1- Usuarios: Gestión de usuarios. Log in, Log out, cambio de contraseña y almacenamiento de usuarios.

2- Libros: Libros que se escriben mediante el editor y luego se almacenan en la BBD y los que se almacenan en la base de datos que han sido subidos por un usuario.
Cada libro contiene:

- Capítulos
- Sinopsis
- Nombre
- Portada
- Autor
- Contenido.* 		
*Lugar donde el usuario agrega a su libro el documento escrito en otro formato, por ejemplo, pdf o epub.

3- Géneros: El usuario puede elegir uno o varios géneros para etiquetar su libro.

4- Capítulos: Cada libro puede contener varios capítulos y cada capítulo puede tener una largura diferente.