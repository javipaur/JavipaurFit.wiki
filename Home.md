

**Bienvenidos a la Wiki del proyecto JavipaurFit 2016**

Este proyecto ha sido desarrollado por Javier Palacio.


Este proyecto consiste en leer los datos de google Fit del usuario predeterminado y después hacer un ranking y representar esos datos en unas gráficas individualizadas por usuario.
De esta manera llevar un pequeño control personal de el ejercicio desarrollado por el usuario de una forma fácil rápida y vistosa.
De esta forma creamos interacción de los usuarios con las nuevas tecnologías y deporte.
La app esta enfocado al los alumnos de la clase de Educación Física. 

**Esta aplicación tiene 2 partes**.
La parte cliente (Usuario Android)
La aplicación que tenemos en este apartado hace lo siguiente.
1. Pedir permisos para leer los datos del Google Fit y también coger datos del usuario.
2. Generamos un objeto con los datos que nos interesa recoger
3. parseamos ese objeto a la nube.

**## y la parte Servidor (resultados obtenidos Web)**
1. Recuperamos los datos recogidos del cliente.
1. dibujamos esos datos gráficamente a través de la librería js plotly.js

Tecnologias usadas

**Parse.com**

Con este servicio web lo que hacemos es alojar los datos parseados de la aplicación andrid en la nube de una forma fácil y rápida.rápida. También nos da la opción de alojar nuestro proyecto web a través de un subdominio y gestionarlo todo desde la misma web.

**Plotly.js**

Esta librería de js la usamos en el entorno cliente web para dibujar los datos recuperados del usuario a través de gráficas.

**GoogleFit**

Con esta librería lo que hacemos es recoger por un lado los datos del usuario  y pedir los permisos a google par que nos deje leer los datos del usuario  asi como nombre,correo... y de la aplicacion google fit como son los pasos.