### **Game Hunter: Entrega Final**

Para el proyecto se utilizó AngularJS Full-Stack generator de Yeoman, herramientas como npm y bower para instalar dependencias, el stack MEAN y utilizamos Grunt para correr el proyecto localmente.

La aplicación web es un catálogo de videojuegos, el cual contiene información como título, fecha de lanzamiento, desarrollador, distribuidor, género(s), plataforma(s), wiki del juego, imagenes. Esta información la obtenemos haciendo request a la API de giant bomb http://www.giantbomb.com/api/.

Dentro de la aplicación es posible buscar juegos dentro del catálogo utilizando una barra de búsqueda, la cual filtra los resultados para que hagan match con el juego buscado. También es posible ordenarlos de forma ascendente y descendente por name, reviews,	 release date, last updated platforms y ID. En el costado izquierdo de la página web hay una sección para filtrar los resultados por plataformas.
 
En la aplicación podemos hacer login, sign-up, change password y log out también la posibilidad de hacer login y sign-up mediante facebook, las credenciales serán guardadas en la base de datos de MongoDB, y desde MongoDB podemos cambiar los roles de los usuarios registrados en los que tendremos el rol de user y el de admin. El rol de admin tiene la caracteristica de que puede eliminar usuarios ya registrados en la página.

Al dar clic en el ID de un juego, podemos ver información más detallada del mismo como name, first release date, platform, developer, publisher, genre, theme, franchises, aliases, cover photo y images. Además si estás logueado puedes hacer comentarios en los juegos, estos incluyen el nombre del usuario, fecha y hora. La Aplicacion web esta Heroku, el url es https://gamehunter.herokuapp.com/ cada vez que modifiquemos el codigo sólo basta hacer gunt build y grunt buildcontrol:heroku para subir los cambios al servidor.

#### **Características del proyecto:**

* Diseño de la tabla para mostrar los videojuegos con sus respectiva informacion (name, reviews, release date, last updated, platforms y ID).
* Barra de búsqueda para buscar juegos por título. 
* Ordenar de forma ascendente y descendente.
* Sección para filtrar los resultados por plataforma
* Deploy de la aplicación web en Heroku.
* Capacidad de hacer login, sign-up,  change password y logout en la aplicación.
* Login y signup mediante Facebook. 
* Rol de admin para eliminar usuarios de la aplicación.
* La aplicación utiliza la API de Giant Bomb para obtener información de los juegos.
* Poner comentarios si estás logueado, estos incluyen el nombre del usuario, fecha y hora.
* Información detallada para cada juego, la cual incluye name, first release date, platform, developer, publisher, genre, theme, franchises, aliases and cover photo.
* Pestaña para ver el overview del juego, imagenes y comentarios.
* Barra de progreso cuando buscas un juego.
