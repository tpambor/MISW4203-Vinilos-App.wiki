Desde el Sprint 1 se vienen realizando una serie de optimizaciones para que el código funcione de la mejor manera posible. A continuación se listarán las optimizaciones implementadas 

### Almacenamiento local (Room y DAOs)
La implementación de almacenamiento local se llevó a cabo mediante el uso de Room y DAOs. Esta estrategia se centra en mejorar la eficiencia al revisar primero si la información requerida está presente en el almacenamiento local. En caso de que los datos no estén disponibles localmente, se realiza una petición a la API correspondiente para obtener la información y, posteriormente, se almacena en la base de datos local. Esta optimización tiene como objetivo reducir la dependencia de la red y mejorar la velocidad de acceso a los datos.

En el **Sprint 3** se avanzó más la estrategia de caché en almacenamiento local. Los datos se actualizan automáticamente si llevan más de un día, y así se consigue un buen equilibrio entre reducir el acceso a la red y ofrecer una buena experiencia al usuario.

### GlideImage
La integración de GlideImage se implementó con el propósito de optimizar la carga y visualización de imágenes en la aplicación. GlideImage es una biblioteca de gestión de imágenes que facilita la carga asíncrona de imágenes, gestiona la memoria eficientemente y realiza almacenamiento en caché. Esta optimización mejora significativamente la experiencia del usuario al proporcionar una carga de imágenes más rápida y eficiente.

### Corutinas
La introducción de corutinas se llevó a cabo para abordar la concurrencia y la gestión eficiente de tareas asíncronas en la aplicación. Se utilizan corutinas en un hilo de entrada/salida (IO) para realizar operaciones que podrían bloquear el hilo principal de la interfaz de usuario. Al utilizar corutinas, se evita el bloqueo del hilo principal y se mejora la capacidad de respuesta de la aplicación, garantizando una experiencia de usuario fluida incluso durante operaciones intensivas.

### Lazy Grid
Se implementaron LazyVerticalGrid y otras instancias de Lazy Grid para optimizar la carga y renderización de elementos en las listas o cuadrículas. Lazy Grid es una técnica que carga y muestra elementos de manera diferida, es decir, solo carga los elementos visibles en la pantalla en lugar de cargar todos los elementos de la lista de una vez. Esto mejora el rendimiento al reducir la carga inicial y permite una experiencia de desplazamiento más suave, especialmente en listas o cuadrículas con un gran número de elementos. 

_**Disclaimer:**_ Como estas optimizaciones se vienen implementando desde el Sprint 1, no tenemos tenemos un punto de coparación, pues ya existían al comenzar el desarrollo del Sprint 2.