🖥️DESCRIPCION GENERAL🖥️
***
Esta herramienta poderosa nos servirá para desarrollar, para almacenar, gestionar y compartir código. Y también son una herramienta valiosa que puede ser utilizada para realizar un seguimiento de la actividad, solucionar problemas, mejorar la seguridad y realizar auditorías.

📖Introducción a los Sistemas POSIX.  (15 & 17/01/2024)
***
POSIX (Portable Operating System Interface) es un conjunto de estándares abiertos que definen una interfaz de programación de aplicaciones (API) para sistemas operativos. La API POSIX define un conjunto de funciones y llamadas al sistema que permiten a las aplicaciones interactuar con el sistema operativo de una manera uniforme, independientemente de la plataforma específica en la que se ejecuten.

Los sistemas POSIX proporcionan una interfaz para la programación y la ejecución de aplicaciones en entornos Unix, permitiendo al código una fuente escrito para un sistema POSIX pueda ejecutarse en otros sistemas compatibles. Esto ha contribuido significativamente en distintas variantes de sistemas operativos Unix, facilitando el desarrollo de software portátil y robusto.

📖BASH.  (22 & 24/01/2024)
***
BASH, que significa "Bourne Again Shell", es un intérprete de comandos y un lenguaje de scripting utilizado principalmente en sistemas operativos tipo Unix y Linux. Es una de las muchas variantes de shell disponibles para estos sistemas y es una evolución del shell original de Unix, llamado "Bourne Shell" (sh), creado por Stephen Bourne. BASH ofrece una interfaz de línea de comandos que permite interactuar con el sistema operativo ejecutando comandos. También es un lenguaje de scripting que permite la automatización de tareas, la creación de secuencias de comandos y la manipulación de archivos y datos.

📖SCRIPTS.  (29 & 31/01/2024)
***
Los scripts son archivos de texto que contienen una serie de instrucciones o comandos que se ejecutan secuencialmente para realizar una tarea específica en un sistema informático. Estas instrucciones pueden estar escritas en un lenguaje de scripting como BASH, Python, Perl, PowerShell, entre otros. Los scripts son una herramienta poderosa que se puede utilizar para automatizar tareas, interactuar con el sistema operativo y personalizar el entorno de trabajo. Los scripts pueden ser escritos en diferentes lenguajes de programación y ofrecen una amplia variedad de beneficios para los usuarios.

📖PERMISOS.  (05 & 07/02/2024)
***
En el contexto de los sistemas operativos basados en Unix y Linux, los permisos se refieren a los derechos de acceso que se otorgan a los usuarios y grupos sobre archivos y directorios. Estos permisos determinan quién puede leer, escribir o ejecutar un archivo o directorio. Hay tres tipos de permisos principales en Unix/Linux:

* **Permiso de lectura `(r)`:** Permite al usuario ver el contenido de un archivo o listar el contenido de un directorio.
* **Permiso de escritura `(w)`:** Permite al usuario modificar o eliminar el contenido de un archivo o directorio.
* **Permiso de ejecución `(x)`:** Permite al usuario ejecutar un archivo como un programa o ingresar a un directorio.

📂Los permisos se aplican a tres categorías de usuarios:

* **Propietario (owner):** El usuario que creó el archivo o directorio.
* **Grupo (group):** Un grupo de usuarios que comparten ciertos permisos sobre el archivo o directorio.
* **Otros (others):** Todos los demás usuarios que no son el propietario ni pertenecen al grupo especificado.

🖱️Los permisos se muestran de manera visible en la línea de comandos de Unix/Linux cuando se utiliza el comando ls -l para listar el contenido de un directorio. Por ejemplo: `-rw-r--r-- 1 usuario grupo 1234 feb 23 10:00 archivo.txt`

🖱️Para cambiar los permisos de un archivo o directorio, se utiliza el comando `chmod`. Por ejemplo, para dar permiso de escritura al propietario de un archivo, se puede usar: `chmod u+w archivo.txt`

En Bash, los permisos se aplican a archivos y directorios utilizando el comando chmod. Aquí algunos ejemplos de cómo se pueden establecer permisos en Bash:

* Establecer permisos de lectura, escritura y ejecución para el propietario del archivo: `chmod u+rwx archivo.txt`. Esto otorga permisos de lectura, escritura y ejecución al propietario del archivo archivo.txt.
* Establecer permisos de lectura y escritura para el grupo y solo permisos de lectura para otros: `chmod g+rw o+r archivo.txt`. Esto otorga permisos de lectura y escritura al grupo del archivo archivo.txt, y solo permisos de lectura para otros usuarios.
* Establecer permisos de ejecución para todos (usuario propietario, grupo y otros): `chmod +x script.sh`. Esto otorga permisos de ejecución al script script.sh para todos los usuarios.
* Quitar permiso de escritura al propietario: `chmod u-w archivo.txt`. Esto quita el permiso de escritura al propietario del archivo archivo.txt.
* Establecer permisos en formato octal: `chmod 755 script.sh`. Esto establece permisos de lectura, escritura y ejecución para el propietario del archivo (7), y permisos de lectura y ejecución para el grupo y otros (5).