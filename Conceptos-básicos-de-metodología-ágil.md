### Integración continua:
 Es integrar cambios en el código de manera periódica y automatizada permitiendo detectar errores. Una herramienta de integración continua es Travis CI que muestra los cambios automáticamente del código y en el caso de tener un error se ve en el build . Travis se incorpora creando un archivo .travis.yml dentro del proyecto.En waffle.io cada vez que pusheamos los cambios se fusionarán en el proyecto una vez revisados y aprobados.

***

### Backlog producto:
 Son todas las tareas que se desean llevar a cabo explayadas y visualizadas a modo de users stories. Estas tareas pueden comenzar a realizarse en las iteraciones ,que enmarcan las tareas en desarrollo ,y donde pueden particionarse en más tareas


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
  
***

### Criterios de aceptación:
Son los requerimientos básicos que deben cumplirse para definir la historia del usuario.
En el proyecto se crean cuando se crean las issues.

***

### Estimación:

 Es un valor que otorga un orden en la planificación del código ya que permite tener una noción del grado de dificultad que representa cada user story, esto nos permite programar organizadamente.
 En este proyecto se estipula la estimación a través de valores de tipo Fibonnacci que se seleccionan en la configuración _Size/estimate_ 

***

### Users stories:
 En estas se escriben las historia de los usuarios, o sea, representa la necesidad del usuario que a posteriori se verá explayada en la aplicación que usará. Estas pueden tener asignado un "valor del cliente"(representa el orden el cual indicará prioridad de codificación más inmediata a ser resuelta) y "history point"(que es la estimación que indica el grado de dificultad que contiene el código).


***


