#  Proyecto integrador: Sistema de gestión para repositorios digitales
El propósito de este proyecto es desarrollar una herramienta de software la cual nos permita poder manejar repositorios de forma digital, con el objetivo de poder facilitar el acceso, visualización y utilización de una gran cantidad de recursos digitales proporcionados por bibliotecas de la universidad de colima que pretenden brindar mejores servicios de información. Esta aplicación debe de realizar ciertas tareas específicas:

-Clasificar y organizar los anteriormente mencionados recursos digitales para poder encontrar la información de manera más eficaz de acuerdo a su categoría

-Brindar una interfaz al usuario intuitiva y con un diseño agradable al usuario

-Poder proporcionar herramientas con las que los usuarios o las personas que interactúen con los recursos puedan brindar ciertas cosas como herramientas, valoraciones, comentarios, etc.

El avance que se ha realizado respecto a este proyecto es el siguiente:

## Dirección de proyectos
Basándonos en ello, realizamos una EDT que incluye todas las actividades del proyecto, se creamos una tabla de precedencia de actividades, en donde se enlistan las actividades con sus respectivos tiempos y la tarea que procede de cada una, una vez realizada la tabla de precedencia tomando en cuenta los tiempos de cada tarea se realizó un diagrama de red de las actividades y una gráfica de Gantt además de una tabla de tiempos y holguras de las tareas representadas en el diagrama de red


## Interacción humano computadora (IHC)
Se crearon las personas que interactuaran con el software, para definirlos tuvimos que considerar diferentes aspectos entre ellos las necesidades que presenta y cómo podemos ayudarlo a satisfacer esas necesidades, de esta manera se definen mejor los usuarios finales. También se realizaron 3 escenarios en los que se describe como sera la interacción del usuario con el software y la funcionalidad que este debe de tener realizando una tarea específica, proporcionando ejemplos de su uso. 
Entregamos prototipos de los avances realizados,esto se hizo utilizando prototipos en papel empleando la tecnica del mago de oz,en donde se representa el comportamiento del software empleando interfaces dibujadas. Por ultimo realizamos pruebas de software con los usuarios potenciales que utilizaran el software como los son alumnos y bibliotecarios. Para esto le pedimos a 5 bibliotecarios y 5 estudiantes si podian participar en las pruebas, realizamos grabaciones de la actividad en el software y sus rostros para poder notar sus expresiones, asi como notas de su comportamiento durante la prueba.
## Bases de datos
Se presento un diseño final del diagrama entidad-relación representando los atributos, asignaciones y relaciones entre las diferentes entidades que interactuaran en el proyecto. Posteriormente este modelo de base de datos fue implementado mediante el uso del framework de java sprint, realizamos los metodos correspondientes y los controladores para poder almacenar los registros y realizar diferentes operaciones para acto seguido crear la base de datos una vez levantado el servidor.
## Programación distribuida
Se crearon las clases respectivas para cada entidad y asignación indicadas en el diagrama entidad-relación realizado en bases de datos utilizando el lenguaje de programación Java. Posteriormente una vez creada la base de datos y haber realizado pruebas de que todo funciona correctamente realizamos deploy del servidor en heroku, de esta forma al realizar las vistas, cuando necesitemos realizar peticiones al servidor ya no sea necesario hacerlo en local, si no que hacerlas a la url en la que el servidor fue deplogueado, de igual forma con las vistas.

## Pendiente
En las pruebas realizadas en IHC nos percatamos de algunos detalles, que aunque no son muy notables, no debemos ignorar. Lo primero es al momento de realizar una busqueda debemos de ingresar las palabras tal cual como estan en el recurso ingresado, si un producto cuenta con su titulo en mayusculas, estas deben ser ingresadas en mayusculas, lo segundo es al momento de eliminar un recurso, cuando el usuario ingresa al repositorio y da clic en eliminar un producto este es eliminado correctamente, pero la pagina no se refresca, por lo que el cambio no es reflejado
## Cloud compu 
Se hizo deploy del backend realizadon con spring a heroku para de esta manera hacer las peticiones a la url determinada en lugar de local, tambien se realizo deploy de la parte visual(frontend) a heroku por lo que se puede visualizar la aplicacione en el siguiente link http://uchub.herokuapp.com/
