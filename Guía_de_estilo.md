# 1. Introducción 

> Esta guía de estilo tiene como objetivo mantener un código consistente, legible y fácil de mantener dentro del proyecto Recetario YUM.

# 2. Nomenclatura

* Python/Django:

> * Clases → CamelCase

> * Funciones y variables → snake_case 

> * Constantes → UPPER_CASE

* Proyecto en general 

> * archivos → snake_case
> * Los archivos html deben estar correctamente identados

# 3. Estructura de carpetas

project/
> app_name/
> models.py
> views.py
> forms.py
> urls.py
> templates/app_name/
> static/app_name/

* Los archivos compartidos entre apps deben ir en la app core
* Cada aplicación contiene sólo lo que únicamente ella usa
* La autenticación tiene su propia aplicación

# 4. Comentarios
* Se usará la menor cantidad de comentarios con el objetivo de mantener el código legible y poco cargado. 
* Al finalizar cada etapa del proyecto se buscará dejar documentación en la wiki y el readme.md con las instrucciones del programa y sus particularidades.


# 5. Modo de uso

Para garantizar que esta guía de estilo se cumpla dentro del proyecto, se seguirán las siguientes prácticas:

* Lectura inicial y acuerdo de equipo

> > * Todos los integrantes deben conocer esta guía antes de comenzar a contribuir.

> > * Si surge alguna situación no contemplada, se propondrá una regla y se documentará para futuras versiones.

* Estructura de carpetas y archivos

> > * Cada nuevo módulo, componente o vista debe crearse siguiendo la organización definida.

> > * Si alguien propone un cambio en la estructura, este debe discutirse en el equipo antes de aplicarse.

* Formato automático del código

> * En lo posible se usará para Flask8 como linter, o se intentarán seguir sus lineamientos.

* Revisiones de código (Code Review)

> * Todo cambio en el repositorio debe pasar por una revisión de otro integrante del equipo.

> * Durante la revisión, además de la lógica, se verificará que se respeten las reglas de estilo (nombres, comentarios, documentación, estructura).

* Actualización de la guía

> * Esta guía es un documento dinámico y podrá actualizarse si el equipo lo considera necesario.

> * Cualquier cambio en la guía debe comunicarse a todos los integrantes.



