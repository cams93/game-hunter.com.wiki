### **Game Hunter: Segundo Milestone**

Para el segundo entregable de nuestra aplicación web añadiremos la funcionalidad de hacer login, sign-up y logout también la posibilidad de hacer login y sign-up mediante facebook, las credenciales serán guardadas en la base de datos de MongoDB desde MongoDB podemos cambiar los roles de los usuarios registrados en los que tendremos el rol de user y el de admin. El rol de admin tiene la caracteristica de que puede eliminar usuarios de registrados en la página y tanto el user como el admin tendrán la posibilidad de hacer comentarios en los juegos, esta última funcionalidad será implementada en la entrega final.

Tambien otra de las cosas que hicimos fue hacer deploy d ela pagina en Heroku, esta es la pagina del servidor https://gamehunter.herokuapp.com/ cada vez que modifiquemos el codigo solo bastara hacer gunt build y grunt build:heroku para subir los cambios al servidor.

Y la ultima funcionalidad que se le agrego es que ahora la aplicacion web utiliza la API de Giant Bomb http://www.giantbomb.com/api/ para obtener informacion de los juegos que se encuentran en su base de datos y la tabla del catalogo de videojuegos ahora es responsive para que se adecue a distintas resoluciones de pantalla. 


#### **Entregables segundo milestone:**

* Tabla para mostrar los videojuegos con sus respectivas características (cover, titulo, fecha de lanzamiento, desarrollador, distribuidor, género(s) y plataforma(s)) ahora es responsive.
* Deploy de la aplicación web en Heroku https://gamehunter.herokuapp.com/.
* Capacidad de hacer login, sign-up y logout en la aplicación.
* Login y signup es posible hacerlo mediante Facebook. 
* Rol de admin para eliminar usuarios de la aplicación y rol de user en el que para la entrega final se añadirá la posibilidad de hacer comentarios en los juegos.
* La aplicación ahora utiliza la API de Giant Bomb para obtener información de los juegos.
