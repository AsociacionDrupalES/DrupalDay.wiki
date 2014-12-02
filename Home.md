# Drupal Day 

Esta es la base para las webs de Drupal Day.

# Instalación

Esta instalación esta lista para poder subirse a donde corresponda de manera publica.

En estos momentos se esta debatiendo cual es el mejor proceso para llevar a cabo estas tareas.

Tenemos pendiente gestionar la base datos para al menos tener la escrutura minima de inicio.

# Peculiaridades

Se ha actualizado a jquery versión 1.7 para que funcione responsive_menu junto a nice_menus. Hay que decirle a responsive menu cual el id de la capa a ponerle responsive, en este caso *navigation* y voila. Zen tiene un region *navigation*, lo que se hace es desactivar "main menu" y en la región *navigation*  se pone un nice menú 1 y con el menú "main menu".

# Contribuidores

* keopx 
* ckrina
* karmen

# Contribuir en este repo
Para contribuir en este repo primero hazte un fork y clonate TU fork :)
Echa un vistazo a los issues y habla con organizador para que te autorice y asigne el issue que quieras contribuir. Por favor no lo hagas directamente porque a veces algunos issues no están asignados pero puede que alguien ya lo esté haciendo.

Montar el entorno local. 
- Clona tu fork. 
- Cambiate a la rama "dev" ( git checkout origin dev )
- Crea un settings.php para tu instalación local.
- Habla con el organizador para que te pase una copia de la DB y los files.

### Notas útiles
Para entrar como admin recuerda que con "drush uli" puedes loguearte.
Cualquier parche que crees o uses ponlo en "UTIL/patches/[MODULO]" junto a un readme.txt que indique el nombre del parche y que cosa soluciona. Puedes tomar ejemplo de los que ya hay.


