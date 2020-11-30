# 🔐 RedesHost.com🔐


## Detalles del funcionamiento de la aplicación.

Lo primero que se debe realizar para el funcionamiento de la aplicación es ejecutar el servidor específicamente la clase "Server" o el cual nos despliega la siguiente ventana:

 ![Servidor](https://i.ibb.co/4RbY5L9/image.png) 

Ya tienes la aplicación corriendo ahora tienes que levantar el servidor, a continuación vamos a probar el servidor HTTPS, así que selecciona el botón HTTPS y la interfaz se verá así:

![Servidor HTTP corriendo](https://i.ibb.co/fp8JzgM/image.png) 

Y listo ya tienes el servidor HTTPS corriendo en tu computador:

Ahora puedes abrir el navegador y escribir la siguiente dirección e ingresar:
```
https://localhost:8080
```
![localhost](https://i.ibb.co/QQ9BRZM/image.png)

Una vez ingresado al link se podrá ver  un página web cómo está en donde se listan los archivos .html que hay en el servidor

![](https://i.ibb.co/hKJfrqB/imagen.png)

Puede seleccionar cualquiera de ellas y ver que el servidor redirecciona a esas páginas en la siguiente imagen se seleccionó Venta.

![](https://i.ibb.co/374Tbd1/imagen.png)

Se puede observar que la dirección pasa por el localhost y por el puerto 8080 lo que quiere decir que se está útilizando el servidor que se ejecuta.

Y se puede observar el candadito de conexión segura por ser HTTPS, en este caso estamos usando firefox y lanza una alerta y es porque el certificado que estamos usando es de pruebas y no está respaldado por una institución oficial, esa alerta saldrá diferente en cada navegador.

![https](https://i.ibb.co/bsMdyhW/imagen.png)

A continuación se va probar el servidor HTTP, primero hay que detener el servidor que está corriendo presionando en el botón detener se activarán de nuevo los botones de servidores, se seleccionará HTTP:

![](https://i.ibb.co/yns5SmZ/imagen.png)

Ahora puedes abrir el navegador y escribir la siguiente dirección e ingresar:
```
http://localhost:8080
```
Una vez ingresado al link se podrá ver la misma web anterior pero está vez sin el candadito que representa la seguridad HTTPS:

![](https://i.ibb.co/J3DzjZj/imagen.png)

De igual forma puedes navegar por las páginas y ver su contenido. Si quieres ver nuevas páginas basta con que crees nuevos archivos html en el directorio files del proyecto.

