6.

## GitHub Wiki

En GitHub, una wiki es una página o conjunto de páginas que se asocian con un repositorio para proporcionar documentación y recursos adicionales sobre un proyecto. Las wikis son útiles para compartir información con los colaboradores o usuarios de un repositorio, como guías, instrucciones, diagramas, ideas, políticas, y más.

### ¿Para qué suele usarse una wiki?

Las wikis se utilizan para varios propósitos, incluyendo:

- **Documentación**: Proporcionar detalles sobre cómo usar el proyecto, instalarlo, configurarlo o contribuir a él.
- **Guías de desarrollo**: Incluir guías sobre cómo estructurar el código, convenciones de estilo, y procedimientos de desarrollo.
- **Diagramas y flujos de trabajo**: Mostrar diagramas de flujo, diagramas de clases, diagramas de secuencia, entre otros.
- **Historial de cambios**: Registrar los cambios significativos en el proyecto a lo largo del tiempo.
- **Ideas y discusión**: Servir como un espacio para discutir ideas futuras, características, o problemas potenciales.
- **FAQ**: Proporcionar respuestas a preguntas frecuentes sobre el proyecto.
7.
## Memoria Dinámica

### Características:
- La memoria dinámica se reserva en tiempo de ejecución mediante funciones como `malloc`, `calloc`, o `realloc` en C.
- Permite una gestión flexible de la memoria, lo que significa que puedes reservar y liberar memoria según las necesidades de tu programa.
- La memoria dinámica se almacena en el heap, que es una parte de la memoria que puede crecer o decrecer en tamaño.
- Se accede a ella a través de punteros.

### Cuándo usar:
- Se debe usar cuando no se conoce de antemano el tamaño de los datos que se manejarán.
- Es útil para trabajar con estructuras de datos dinámicas como listas enlazadas, pilas, colas, árboles, etc.
- Útil cuando se necesita ajustar el tamaño de los datos durante la ejecución del programa.

## Memoria Estática

### Características:
- La memoria estática se reserva en tiempo de compilación.
- Incluye variables globales, estáticas y locales en funciones.
- Se almacena en el stack o en una sección de datos estáticos, dependiendo de la naturaleza de la variable.
- Las variables tienen un tamaño y tipo fijos, determinados en tiempo de compilación.

### Cuándo usar:
- Se debe usar cuando se conoce de antemano el tamaño y tipo de los datos que se manejarán.
- Es útil para optimizar el rendimiento cuando no es necesario un manejo dinámico de la memoria.
- Útil cuando se quieren mantener datos entre llamadas a funciones (variables estáticas).


