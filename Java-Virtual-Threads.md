<img src="https://inside.java/images/Loom.png" width="600"/>

> Imagen tomada de: "Networking and I/O with Virtual Threads", Inside.java, 2021.  
Fuente: https://inside.java/2021/05/10/networking-io-with-virtual-threads/

Antes una breve descripción para definir el concepto de un hilo: es una secuencia de instrucciones que pueden ejecutarse independientemente dentro de un programa, lo que permite la multitarea simultánea. Practicamente es una unidad de ejecución, donde se usa cuando se necesita ejecutar más de una tarea a la vez para mejorar el rendimiento y el tiempo de ejecución general en un programa.

## 1. Descripción general de los hilos virtuales

En el mundo de la programación concurrente, con la llegada de los hilos virtuales (**virtual threads**), ofrecen ser una alternativa más eficiente a los modelos de subprocesos tradicionales, resultan ser una implementacion ligera de `java.lang.Thread` introducida por el **Proyecto Loom** en Java, que busaca simplificar la programacion concurrente en Java; los hilos virtuales son una **nueva forma más liviana** de crear hilos en Java. A diferencia de los hilos de plataforma tradicionales, un hilo virual no esta vinculado permanentemente a un hilo del sistema operativo, lo que es pesado y limitado, los hilos virtuales permiten reducir significativamente el esfuerzo de escribir y mantener aplicaciones concurrentes de alto rendimiento. Si un hilo virtual se bloquea esperando una operación (como leer un archivo o consultar una base de datos), la JVM (**Java Virtual Machine**) lo pausa, y libera el hilo del sistema operativo que estaba usándolo, para que ese hilo pueda ser usado por otro hilo virtual, esto permite mejor aprovechamiento de los recursos. Los hilos virtuales en general suelen tener una pila muy reducida, permitiendo a la JVM soportar millones de ellos en un solo proceso. Los hilos virtuales aportan un modelo de concurrencia “**un hilo por tarea**” muy escalable para tareas que pasan mucho tiempo bloqueadas en I/O. En lo principal los hilos virtuales son hilos ligeros, pausables y reanudables, gestionados por la JVM. Su naturaleza no bloqueante, altamente escalable y desacoplada del sistema operativo los convierte en una herramienta poderosa para escribir código concurrente de manera simple y eficiente, sin sacrificar rendimiento.

## 2. Conceptos fundamentales

### 2.1 Carrier threads vs Virtual threads 

Los carrier threads (o "**hilos portadores**"), nos referimos a los hilos tradicionales del sistema operativo que se usan internamente para ejecutar hilos virtuales. En el nuevo modelo de Loom aparecen tres terminos relacionados. El **hilo de plataforma** (o carrier thread cuando lleva un hilo virtual) es el hilo nativo del SO que ejecuta código Java. La JVM programa los hilos virtuales (montándolos sobre hilos de plataforma), mientras que el SO programa los hilos de plataforma el llamado _carrier_ para ejecutar su código. Si el hilo virtual se bloquea (por ejemplo en una lectura de red), se desmonta y libera su hilo portador, permitiendo reutilizarlo para otros hilos virtuales.

<img src="https://media.licdn.com/dms/image/v2/D4D12AQGrXvmVuiCY6w/article-inline_image-shrink_1000_1488/article-inline_image-shrink_1000_1488/0/1731348336834?e=2147483647&v=beta&t=SLCJ9IdUDcSNyuEuBeMdxfnqu4xKhgEbt8MXMQCVNCg" width="800"/>
 
Los tres terminos se definen como: 

- **Hilo de plataforma** : hilo tradicional (creado y gestionado por el sistema operativo).

- **Hilo virtual** : hilo liviano (creado por Java, muy eficiente y escalable).

- **Hilo portador** : hilo de plataforma usado por Java internamente para ejecutar hilos virtuales.

### 2.2 Bloqueo y escalabilidad 

Los hilos virtuales ofrecen una gran ventaja en cuanto al manejo del bloqueo y la escalabilidad. A diferencia de los hilos tradicionales, que cuando se bloquean por una operación de entrada/salida (I/O) siguen ocupando recursos del sistema, los hilos virtuales liberan automáticamente el hilo real (portador) que los ejecuta, permitiendo que otros hilos virtuales sigan trabajando. Esto evita que el sistema se sature y permite manejar miles o millones de tareas al mismo tiempo. Los hilos virtuales no son más rápidos que los hilos normales, pero permiten un rendimiento o throughput mucho mayor cuando hay muchas tareas concurrentes, no mejoran la velocidad de una sola tarea, pero sí permiten hacer muchas más al mismo tiempo, sin saturar el sistema, los hilos virtuales brindan escalabilidad casi infinita mientras liberen hilos nativos cuando bloquean.

### 2.3 Cambios y extensiones introducidas en Java 

- Java añade nuevas APIs para usar hilos virtuales fácilmente.
- `Thread.ofVirtual().start(...)` crea un hilo virtual directamente.
- `Executors.newVirtualThreadPerTaskExecutor()` lanza un hilo virtual por tarea.
- Migrar es simple: solo cambia el *factory* o *executor* a su versión virtual.
- Las librerías estándar (como `ReentrantLock`, `Future.get()`) ahora cooperan con hilos virtuales sin bloquear hilos del sistema.
- Desde Java 19/20 (Proyecto Loom), el JDK incluye:
  - Nuevos *builders* de hilos (`Thread.Builder.OfVirtual`)
  - Ejecutores optimizados
  - APIs de concurrencia estructurada

### 2.4 Concurrencia estructurada (Structured Concurrency)

La concurrencia estructurada es otro concepto introducido con Loom (JEP 453). La idea es tratar un conjunto de tareas concurrentes relacionadas como una unidad lógica, lo que simplifica el manejo de errores y cancelaciones. En Java 21 aparece la clase `StructuredTaskScope` (en `java.util.concurrent`) que permite lanzar y coordinar un grupo de subtareas en hilos (virtuales) de forma anidada. Esto garantiza que las subtareas terminen antes de continuar, y permite cancelar todas juntas en caso de error. En definitiva, la concurrencia estructurada proporciona primitivas de mayor nivel para orquestar paralelismo de forma segura.

## 3. Ventajas y desventajas de los hilos virtuales

- **Ventajas Principales:** Los hilos virtuales permiten escribir código concurrente de forma simple, usando el modelo tradicional "**un hilo por petición**", pero sin el alto costo en recursos. Son muy ligeros, consumen poca memoria, y permiten escalar a millones de tareas sin necesidad de programar de forma asíncrona ni usar callbacks. Son ideales para tareas que esperan por I/O (como llamadas a bases de datos o redes), y se integran bien con el modelo de hilos ya existente en Java.

- **Desventajas y limitaciones:** No están diseñados para tareas intensivas en CPU. Como muchos hilos virtuales comparten pocos hilos reales, el trabajo pesado puede causar competencia y bloquear el sistema. Además, si un hilo virtual entra en un `synchronized` o código nativo, puede quedar “fijado” y no liberar su hilo portador. También puede haber incompatibilidades con librerías antiguas. Por eso, su mayor beneficio está en tareas I/O, no en procesamiento intensivo.


## 4. Escenarios ideales de uso

Los hilos virtuales brillan en aplicaciones de alto rendimiento con muchas tareas concurrentes bloqueantes. Ejemplos típicos incluyen:

- **Servidores web/microservicios** donde cada petición abre conexiones I/O (bases de datos, servicios externos, archivos). Con hilos virtuales puede asignarse un hilo por solicitud sin miedo a agotar recursos.

- **Procesamiento de redes o APIs REST** que lanzan múltiples llamadas HTTP o consultas a otros servicios. Cada llamada bloqueante libera el hilo OS, permitiendo un paralelismo masivo.

- **Tareas batch o pipelines** donde se procesan muchas URLs, archivos o datos simultáneamente (p.ej. scraping de páginas, lectura de ficheros en paralelo). Nuestro ejemplo práctico de visitar 203 URLs para contar enlaces internos es justo un caso I/O-bound ideal.

- **Frameworks GUI o móviles** donde no se quiere congelar el hilo principal, pero tampoco recurrir a programación explícitamente asíncrona. Un hilo virtual puede encargarse de tareas de fondo sin más complicaciones.

En general, cualquier tarea que pase gran parte del tiempo esperando (I/O, sleep, locks de alta contención) puede aprovechar hilos virtuales para aumentar la concurrencia sin reescribir el código. En cambio, no convienen para cálculos prolongados puros (al sortear en CPU, sería mejor usar hilos de plataforma fijos o stream paralelos tradicionales).

## 5. Comparación con otros lenguajes y paradigmas concurrentes

- **Go** usa **goroutines**, hilos ligeros multiplexados en hilos OS con **scheduling preemptivo** (el runtime puede interrumpir cualquier goroutine). Java Virtual Threads usan **scheduling cooperativo**, donde el hilo cede el portador solo en operaciones bloqueantes. Ambos simplifican la concurrencia I/O-bound, pero difieren en cómo gestionan la ejecución.

- **Kotlin** tiene **corutinas**, que requieren usar palabras clave (`suspend`) y un modelo de concurrencia estructurada, adaptándose a múltiples plataformas. Son más abstractas y enfocadas en sistemas altamente concurrentes basados en eventos, mientras que los hilos virtuales de Java modernizan código tradicional sin cambiar a un estilo asíncrono.

- **Rust y C++** usan async/await con futuros y runtimes (como Tokio) para manejar muchas tareas ligeras. Estas tareas deben ser explícitamente asíncronas y requieren puntos de suspensión, a diferencia de los hilos virtuales que permiten programación imperativa sin cambiar el estilo.

En resumen, aunque Go, Kotlin y Rust ofrecen mecanismos similares para manejar concurrencia, los hilos virtuales de Java se destacan por ser una evolución directa y más fácil de integrar en código existente.


## 6. Opinión personal sobre su evolución futura

Creo que los hilos virtuales van a cambiar mucho la forma en que hacemos concurrencia en Java. Son una manera más simple y eficiente de manejar muchas tareas al mismo tiempo, especialmente las que esperan por I/O. Aunque la adopción será gradual porque Java es tradicional, creo que pronto serán la forma principal para escribir código concurrente, haciendo todo más fácil y aprovechando mejor los recursos del sistema.

## 7. Implementaciones en Java con hilos virtuales

A continuacion se plantea un problema, donde es posible ser resuelto por hilos virtuales:

Dado un listado de URLs (links a páginas Web), se necesita visitar cada una de ellas para encontrar y contar cuantas otras URLs internas tiene la página Web, para finalmente almacenar en un nuevo archivo los resultados obtenidos. En el nuevo archivo se necesita almacenar al URL y la cantidad de URLs internas que esta tiene.

#### Desarrollo: 

Para resolver este problema solo con las librerías propias de Java, se pensó en una forma de hacer todo sin usar herramientas externas. Se usó `HttpClient` para conectarse a las páginas web y traer el contenido, y luego se usaron expresiones regulares (`Pattern` y `Matcher`) para buscar dentro del HTML los enlaces internos. Para hacer que el programa sea rápido, se usaron hilos virtuales, que permiten procesar muchas URLs al mismo tiempo sin consumir mucha memoria.

[Solución.](https://github.com/magomez36/ProgramacionAvanzada_ManuelGomez/tree/main/Proyects/IntroducingVirtualThreads/src/main/java/URLsCounter)

## 8. Conclusión

En conclusión, los hilos virtuales representan una gran mejora para la programación concurrente en Java. Permiten manejar muchas tareas de forma más eficiente, con menos consumo de recursos y sin complicar el código. Gracias a su integración con el modelo tradicional de hilos, facilitan la migración y el desarrollo de aplicaciones escalables. Aunque no son ideales para tareas intensivas en CPU, su uso en escenarios I/O, promete transformar cómo se escriben aplicaciones modernas en Java.
