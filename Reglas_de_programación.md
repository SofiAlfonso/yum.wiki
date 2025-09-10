# Reglas para Modelos

* Los modelos deben definirse en models.py y cada clase debe usar CamelCase en su nombre.

* Todos los modelos deben implementar el método __str__ para facilitar la lectura y depuración.

* Relaciones entre modelos (ForeignKey, ManyToMany, OneToOne) deben incluir el parámetro related_name para facilitar las consultas.

# Reglas para Vistas (Views)

* Todas las vistas deben extender de Class-Based Views (CBV), salvo casos muy simples que requieran una función.

* Las vistas deben incluir restricciones de acceso mediante LoginRequiredMixin o su Mixin específico dependiendo del rol (cada Mixin de Login debeheredar de LoginRequiredMixin).

* Toda lógica de negocio debe concentrarse en las vistas o servicios, no en los templates.

* En las vistas con formularios para post debe usarse la etiqueta {% csrf_token %}.


# Reglas para Templates

* Todos los templates deben estar escritos en HTML válido.

* Todo template debe extender de core/base.html para mantener consistencia en estilos y estructura (a menos de que el template haga parte de core/base.html).

* Los nombres de archivos de templates deben estar en snake_case y organizados por vista.

* No se permite incluir lógica compleja en los templates, únicamente estructuras de control (for, if) y filtros de Django.

# Reglas para Rutas (URLs)

* Toda ruta debe estar asociada a una vista definida en views.py.

* El archivo urls.py de cada aplicación debe encargarse de sus propias rutas, y estas deben ser incluidas en el urls.py principal del proyecto.

* Las rutas deben usar nombres en snake_case para facilitar su uso en reverse o {% url %}.
Ejemplo: path("recipes/<int:pk>/edit/", RecipeUpdateView.as_view(), name="recipe_edit").

# Reglas para Formularios

* Todo formulario debe estar definido en forms.py de core, si es compartido, si no en su app correspondiente.

* Debe usarse ModelForm siempre que el formulario represente un modelo.

* Los formularios deben renderizarse en el template usando widgets personalizados cuando sea posible, para mejorar la experiencia de usuario.

# Reglas para Estilo de Código

*  Seguir la guía de estilo Flask 8 en lo máximo posible.

* Nombres de variables y funciones en snake_case.

* Nombres de clases en CamelCase.

* Evitar código duplicado; en su lugar, reutilizar funciones, mixins o plantillas base.

# Reglas para Control de Versiones (Git)

* Se debe usar la metodología Git Flow para el manejo de ramas.

* La rama principal de desarrollo es develop, mientras que main se reserva para versiones estables en producción.

* El nombramiento de las ramas debe seguir el formato:

> **feature/nombre-en-kebab-case → para nuevas funcionalidades.

* Toda nueva rama debe crearse desde develop u otra rama que este basada en develop.

* Antes de fusionar una rama a develop, se debe abrir un Pull Request y esperar revisión por otro integrante del equipo.

* Solo los hotfix pueden fusionarse directamente a develop para atender errores críticos.

* Los commits deben estar redactados en tiempo presente, primera persona y en inglés, siguiendo el formato:

> tipo: descripción breve
