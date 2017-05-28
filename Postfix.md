Hemos instalado en el servidor de nuestra web una herramienta necesaria para el login de los Usuarios.
Se trata de un servicio mail que envía al usuario que quiere registrarse, una URL de validación de correo. A partir de esta URL, el usuario valida su cuenta y puede iniciar sesión en Booker.

**¿Cómo se instala?**

_sudo apt-get install postfix_

![](https://cloud.githubusercontent.com/assets/19407092/26527487/2d19c302-4395-11e7-93a4-acf1ab5110eb.png)

![](https://cloud.githubusercontent.com/assets/19407092/26527488/2d424a70-4395-11e7-82e6-9827e81c69bc.png)

Después de instalar, debemos entrar en nuestra cuenta de correo, la que en todo momento hemos facilitado a Django. Allí deberemos activar el correo para que pueda enviar correos de modo automático. Gmail nos da los pasos apropiados para hacerlo.

Para que todo funcione correctamente, debemos ir al archivo settings.py e indicarle que usaremos el servicio Simple Mail Transfer Protocol (SMTP) o “protocolo para transferencia simple de correo”, es un protocolo de red utilizado para el intercambio de mensajes de correo electrónico entre ordenadores u otros dispositivos (PDA, teléfonos móviles, impresoras, etc).

![](https://cloud.githubusercontent.com/assets/19407092/26527489/2d48e3c6-4395-11e7-8305-c15789967d24.png)

Además, como se puede apreciar en la imagen, debemos indicarle que, para enviar correos, debe usar el puerto adecuado, el 587 usando el correo que figura abajo.