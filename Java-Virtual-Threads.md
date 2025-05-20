
Antes una breve descripción para definir el concepto de un hilo: es una secuencia de instrucciones que pueden ejecutarse independientemente dentro de un programa, lo que permite la multitarea simultánea. Practicamente es una unidad de ejecución, donde se usa cuando se necesita ejecutar más de una tarea a la vez para mejorar el rendimiento y el tiempo de ejecución general en un programa.

## 1. Descripción general de los hilos virtuales

En el mundo de la programación concurrente, la conmutación de contexto desempeña un papel crucial, con la llegada de los hilos virtuales (**virtual threads**), ofrecen ser una alternativa más eficiente a los modelos de subprocesos tradicionales, resultan ser una implementacion ligera de `java.lang.Thread` introducida por el **Proyecto Loom** en Java, que busaca simplificar la programacion concurrente en Java; esto quiere decir que son una **nueva forma más liviana** de crear hilos en Java, están en vista previa desde Java 19 y se volvieron estándar a partir de Java 21. A diferencia de los hilos de plataforma tradicionales, un hilo virual no esta vinculado permanentemente a un hilo del sistema operativo, lo que es pesado y limitado, los hilos virtuales permiten reducir significativamente el esfuerzo de escribir y mantener aplicaciones concurrentes de alto rendimiento, facilitan el trabajo con concurrencia (varias tareas en paralelo), son ideales para aplicaciones que deben manejar muchas **conexiones simultáneas**, como servidores web o servicios que manejan muchas peticiones. Si un hilo virtual se bloquea esperando una operación (como leer un archivo o consultar una base de datos), la JVM (**Java Virtual Machine**) lo pausa, y libera el hilo del sistema operativo que estaba usándolo, para que ese hilo pueda ser usado por otro hilo virtual, esto permite mejor aprovechamiento de los recursos. Los hilos virtuales suelen tener una pila muy reducida, permitiendo a la JVM soportar millones de ellos en un solo proceso. Los hilos virtuales aportan un modelo de concurrencia “**un hilo por tarea**” muy escalable para tareas que pasan mucho tiempo bloqueadas en I/O. En lo principal los hilos virtuales son hilos ligeros, pausables y reanudables, gestionados por la JVM. Su naturaleza no bloqueante, altamente escalable y desacoplada del sistema operativo los convierte en una herramienta poderosa para escribir código concurrente de manera simple y eficiente, sin sacrificar rendimiento.

## 2. Conceptos fundamentales

### 2.1 Carrier threads vs Virtual threads %NT%

En el nuevo modelo de Loom aparecen tres terminos relacionados. El **hilo de plataforma** (o carrier thread cuando lleva un hilo virtual) es el hilo nativo del SO que ejecuta código Java. El hilo virtual es una abstracción ligera gestionada por la JVM. La JVM programa los hilos virtuales (montándolos sobre hilos de plataforma), mientras que el SO programa los hilos de plataforma el llamado _carrier_ para ejecutar su código. Si el hilo virtual bloquea (por ejemplo en una lectura de red), se desmonta y libera su hilo portador, permitiendo reutilizarlo para otros hilos virtuales. En otras palabras, **no hay tres hilos distintos**: sólo hay hilos del SO (plataforma), y éstos se convierten temporalmente en portadores de los hilos virtuales. Por ello, un hilo portador es simplemente un hilo de plataforma con el rol de ejecutar un hilo virtual.

Los tres terminos se definen como: 

- **Hilo de plataforma** : el contenedor de Java para un hilo del sistema operativo (SO) que está programado por el programador de hilos del SO.

- **Hilo virtual** : una abstracción liviana de una tarea que se puede vincular (llamado "montaje" en Java 21) a un hilo de la plataforma y es programada por el programador de hilos virtuales de Java.

- **Hilo portador** : El hilo de la plataforma en el que se monta un hilo virtual.

Un hilo virtual no puede montarse en diferentes hilos portadores durante su ciclo de vida, excepto en ciertos casos en los que esta fijado y debe montarse en el mismo hilo portador cuando una operación de bloqueo desbloquea. El hilo portador subyacente también se bloquea durante la fijación. 

### 2.2 Bloqueo y escalabilidad %NT%

Un beneficio al usar los hilos virtuales radica en la relacion del bloqueo y de la escabilidad. Tradicionalmenete, un hilo de plataforma bloqueado desperdicia un recurso limitado del sistema. En cambio, si un hilo virtual bloquea por I/O, automáticamente libera el hilo portador para que ejecute otro trabajo. Esto elimina el cuello de botella clásico: de miles o millones de tareas I/O intensivas, pueden coexistir sin agotar los hilos del SO. Los hilos virtuales no son más rápidos que los hilos normales, pero permiten un rendimiento o throughput mucho mayor cuando hay muchas tareas concurrentes, no mejoran la velocidad de una sola tarea, pero sí permiten hacer muchas más al mismo tiempo, sin saturar el sistema. En aplicaciones donde la mayor parte del tiempo las tareas esperan I/O (como servidores web, llamadas a BD, etc.), los hilos virtuales brindan escalabilidad casi infinita mientras liberen hilos nativos cuando bloquean.

### 2.3 Cambios y extensiones introducidas en Java %NT%

Java incorpora 
nuevas APIs para aprovechar hilos virtuales. Por ejemplo, la clase `Thread` ofrece un constructor especializado: `Thread.ofVirtual().start(...)` crea e inicia un hilo virtual de inmediato. Igualmente, `Executors.newVirtualThreadPerTaskExecutor()` devuelve un `ExecutorService` que lanza un hilo virtual por cada tarea enviada.

### 2.4 Concurrencia estructurada (Structured Concurrency)

## 3. Ventajas y desventajas de los hilos virtuales

## 4. Escenarios ideales de uso

Los hilos virtuales brillan en aplicaciones de alto rendimiento con muchas tareas concurrentes bloqueantes. Ejemplos típicos incluyen:

- **Servidores web/microservicios** donde cada petición abre conexiones I/O (bases de datos, servicios externos, archivos). Con hilos virtuales puede asignarse un hilo por solicitud sin miedo a agotar recursos.

- **Procesamiento de redes o APIs REST** que lanzan múltiples llamadas HTTP o consultas a otros servicios. Cada llamada bloqueante libera el hilo OS, permitiendo un paralelismo masivo.

- **Tareas batch o pipelines** donde se procesan muchas URLs, archivos o datos simultáneamente (p.ej. scraping de páginas, lectura de ficheros en paralelo). Nuestro ejemplo práctico de visitar 203 URLs para contar enlaces internos es justo un caso I/O-bound ideal.

- **Frameworks GUI o móviles** donde no se quiere congelar el hilo principal, pero tampoco recurrir a programación explícitamente asíncrona. Un hilo virtual puede encargarse de tareas de fondo sin más complicaciones.

En general, cualquier tarea que pase gran parte del tiempo esperando (I/O, sleep, locks de alta contención) puede aprovechar hilos virtuales para aumentar la concurrencia sin reescribir el código. En cambio, no convienen para cálculos prolongados puros (al sortear en CPU, sería mejor usar hilos de plataforma fijos o stream paralelos tradicionales).

## 5. Comparación con otros lenguajes y paradigmas concurrentes

## 6. Opinión personal sobre su evolución futura