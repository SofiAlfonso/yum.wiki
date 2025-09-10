# 1. Filtrar recetas por nombre, ingredientes, mayor y menor valor nutricional

Permite a los usuarios buscar recetas de forma personalizada aplicando filtros por nombre, ingredientes incluidos y valores nutricionales.

¿Dónde inicia?: yum/core/forms.py : 126

# 2. Calcular valor nutricional de la receta con inteligencia artificial

La aplicación integra a gemini para analizar los ingredientes de una receta, su descripción y nombre y así calcular automáticamente su valor nutricional aproximado, facilitando decisiones de alimentación saludable.

¿Dónde inicia?: yum/core/services/nutritional_value.py : 6

# 3. Filtrar usuarios por roles

Los administradores pueden visualizar y organizar a los usuarios de acuerdo con su rol dentro de la aplicación (ejemplo: administrador,  usuario común), optimizando la gestión de los mismos.

¿Dónde inicia?: yum/yum_admins/views.py : 71

# 4. Filtrar tipos de ingrediente por nombre, categoría y usuario

Ofrece la posibilidad de clasificar y buscar ingredientes según su nombre, la categoría a la que pertenecen (ejemplo: animal, vegetal, mineral) y el usuario que los registró.

¿Dónde inicia?: yum/yum_admins/views.py : 257