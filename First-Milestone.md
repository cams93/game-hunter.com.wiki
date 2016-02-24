### **Game Hunter: Primer milestone**

Para el primer entregable de nuestra aplicación web crearemos un repositorio del proyecto, como base usaremos AngularJS Full-Stack generator de Yeoman, herramientas como npm y bower para instalar dependencias, el stack MEAN y utilizaremos Grunt para correr el proyecto localmente.

Se creará un branch en nuestro repositorio llamado “development” y a partir de este se creará el branch “tableFeature”, el cual contendrá los cambios que se hayan agregado al proyecto para el primer milestone y después se hará un pull request y al tener la aprobación del instructor haremos merge a el branch development.

Con el stack MEAN haremos un sitio web dinámico de un catálogo de videojuegos, el cual contendrá información como título, fecha de lanzamiento, desarrollador, distribuidor, género(s) y plataforma(s). Almacenaremos esta información inicialmente en un archivo JSON para cargar esta información a la página por medio de AngularJS, para el segundo milestone se utilizará la API de Giant Bomb para obtener información de su base de datos.

Dentro de la aplicación será posible buscar juegos dentro del catálogo utilizando una barra de búsqueda, la cual filtrará los resultados para que hagan match con el juego buscado. También será posible ordenarlos de forma ascendente y descendente por título, fecha de lanzamiento, desarrollador y distribuidor. En el costado izquierdo de la página web hay una sección para realizar queries de búsqueda más avanzados por medio de checkboxes, los cuales nos permitirán filtrar los resultados por plataforma(s) y género(s), para el primer milestone sólo se entregará el diseño de esta sección de los queries avanzados de búsqueda.

#### **Entregables primer milestone:**

* Diseño de la tabla para mostrar los videojuegos con sus respectivas características (cover, titulo, fecha de lanzamiento, desarrollador, distribuidor, género(s) y plataforma(s)).
* JSON con varios juegos para el análisis de la funcionalidad y visualización de la aplicación web.
* Barra de búsqueda para buscar juegos por título. 
* Ordenar de forma ascendente y descendente nuestro catálogo de videojuegos por título, fecha de lanzamiento, desarrollador y distribuidor.
* Sección para realizar queries avanzados de búsqueda de género(s) y plataforma(s) (únicamente se entregará el diseño de esta sección para el primer milestone).
* Cover de los juegos escalados para que tengan un tamaño de 50 px de ancho y mostrarlos en la tabla del catálogo de videojuegos.