### Integración continua:
 Es integrar cambios en el código de manera periódica y automatizada permitiendo detectar errores con _mvn test -B_. Una herramienta de integración continua es Travis CI que muestra los cambios automáticamente del código y en el caso de tener un error se ve en el build . Travis se incorpora creando un archivo .travis.yml dentro del proyecto.
 En waffle.io cada vez que pusheamos los cambios se fusionarán en el proyecto una vez revisados y aprobados y se verán en la buildHistory de travis.ci.

***

### Backlog producto:
 Son todas las tareas que se desean llevar a cabo explayadas y visualizadas a modo de users stories. Estas tareas pueden comenzar a realizarse en las iteraciones ,que enmarcan las tareas en desarrollo ,y donde pueden particionarse en más tareas.
 En waffle.io aparece como una columna que tiene las tareas a elegir que van a ser agregadas luego en la próxima iteración. En el proyecto puede visualizarse también en el README.md y permitirá ver las cantidad de issues que hay en el backlog.

***

### Control de versiones:
 El control de versiones es la gestión de los cambios del código de un proyecto que se contienen en un repositorio y que se necesite usar servidor. Para esto mismo existen diferentes servicios de software como GitHub, GitLab, etc. .
 En este proyecto se utiliza GitHub y la utilización del mismo se ve desde la utilización del Fork, el clone del proyecto hasta la ejecución de líneas de comandos en la terminal, como por ejemplo:
 `git checkout rama`
 `git add .`
 `git commit -m "primer commit"`
 `git pull` 
 `git status`
 `git stash`
 `git stash list`
 `git apply stash`
 `git push`
 `git log`

Acá se crea el proyecto con su backlog y sus issues,la wiki ,etc. Puede visualizarse el estado se waffle.io y travis.
***

### Criterios de aceptación:
 Son los requerimientos básicos que deben cumplirse para definir la historia del usuario.
En el proyecto se crean cuando se crean las issues en la descripción de waffle.io o desde GitHub ->Ir a NewIssue y agregarlos en la descripción. El código del proyecto debe "acatar" estos requerimientos como punto de referencia para dar por terminada una tarea.

***

### Estimación:
 Es un valor que otorga un orden en la planificación del código ya que permite tener una noción del grado de dificultad que representa cada user story, esto nos permite programar organizadamente.Si es muy alto el valor de la estimación entonces deberá fraccionarse la tarea en más partes.
 En este proyecto se estipula la estimación a través de valores de tipo Fibonnacci que se seleccionan en la configuración _Size/estimate_ en Waffle.io

***

### Users stories:
 En estas se escriben las historia de los usuarios, o sea, representa la necesidad del usuario que a posteriori se verá explayada en la aplicación que usará. Estas pueden tener asignado un "valor del cliente" (representa el orden el cual indicará prioridad de codificación más inmediata a ser resuelta) y "history point"(que es la estimación que indica el grado de dificultad que contiene el código).Como puede verse en [waffle](https://waffle.io/nataliaMarzec/prevencion-acoso).
 Es decir, se representan las tareas con las usersStories, se crea una rama con el mismo número de issue,luego se coloca en el backlog y se asigna un desarrollador(en el caso que participen más de una persona) que se encargará de la codificación de la misma. Una vez codificada en el proyecto y después de haber actualizado el mismo se agregan, commitean y pushean. Una vez pusheado se crea un pull resquest y una vez revisada y aprobada se mergeará y cerrará la issue.
 Cuando se pushee se correrá un build de Travis que validará este código con mvn test.

***

### Conclusión:
El crear un archivo .travis.yml  y probar con _mvn test_ los cambios que se hicieron en el proyecto podrán visualizarse:[Ver aquí](https://travis-ci.org/nataliaMarzec/prevencion-acoso) .Y también de ser un build con etiqueta "passing" poder seguir agregando código.
También el usuario que quiera clonar el proyecto puede verificar según el estado de la imagen build si es propicio hacerlo o no.
En Waffle.io se enlaza con GitHub cuando agregas el proyecto al primero y luego a partir de la creación de issues las tareas se reparten y recorren una serie de columnas desde el Inbox hasta el Done (según modelo seleccionado).A partir de allí cada vez que se mergee podremos dar por cerrada una tarea y comenzar con otra seleccionada del backlog la cual ingresará a la iteración y asi sucesivamente hasta la finalización del proyecto.
En este proyecto en particular todos los cambios se agregan directamente al master.

***


