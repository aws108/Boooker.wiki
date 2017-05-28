Hemos instalado en el servidor de nuestra web una herramienta necesaria para el login de los Usuarios.
Se trata de un servicio mail que envía al usuario que quiere registrarse, una URL de validación de correo. A partir de esta URL, el usuario valida su cuenta y puede iniciar sesión en Booker.

¿Cómo se instala?

sudo apt-get install postfix



Después de instalar, debemos entrar en nuestra cuenta de correo, la que en todo momento hemos facilitado a Django. Allí deberemos activar el correo para que pueda enviar correos de modo automático. Gmail nos da los pasos apropiados para hacerlo.

Para que todo funcione correctamente, debemos ir al archivo settings.py e indicarle que usaremos el servicio Simple Mail Transfer Protocol (SMTP) o “protocolo para transferencia simple de correo”, es un protocolo de red utilizado para el intercambio de mensajes de correo electrónico entre ordenadores u otros dispositivos (PDA, teléfonos móviles, impresoras, etc)