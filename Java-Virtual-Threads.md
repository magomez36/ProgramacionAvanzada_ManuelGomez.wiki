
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

La concurrencia estructurada es otro concepto introducido con Loom (JEP 453). La idea es tratar un conjunto de tareas concurrentes relacionadas como una unidad lógica, lo que simplifica el manejo de errores y cancelaciones. En Java 21 aparece la clase `StructuredTaskScope` (en `java.util.concurrent`) que permite lanzar y coordinar un grupo de subtareas en hilos (virtuales) de forma anidada. Por ejemplo, se crea un scope, se forkean varias tareas (cada una en su hilo individual, típicamente virtual), y luego se une (join) en bloque para esperar todas o al primero exitoso. Esto garantiza que las subtareas terminen antes de continuar, y permite cancelar todas juntas en caso de error. En definitiva, la concurrencia estructurada proporciona primitivas de mayor nivel para orquestar paralelismo de forma segura.

## 3. Ventajas y desventajas de los hilos virtuales

- **Ventajas principales**: Los hilos virtuales permiten escribir código concurrente sin reescribirlo en estilo asíncrono. El modelo “un hilo por petición” vuelve factible sin penalización de recursos, lo que simplifica el desarrollo. Son muy ligeros de asignar: un JVM puede alojar millones de ellos. Reducen el footprint de memoria respecto a miles de hilos del SO, y eliminan en gran medida la necesidad de librerías basadas en callbacks o reactivo. Como señala la Spring Blog, las razones para programar de forma asíncrona “desaparecen” si asumimos que el código corre en hilos virtuales, ya que se puede seguir usando I/O bloqueante sin bloquear hilos de OS. En resumen, los hilos virtuales aumentan la escalabilidad en tareas I/O-bound, reducen la complejidad (evitando “infierno de callbacks”) y se integran con el modelo de hilos existente. 

- **Desventajas y limitaciones**: Pese a sus ventajas, los hilos virtuales no son una panacea.** No están pensados para trabajo intensivo de CPU**. Dado que muchos hilos virtuales comparten unos pocos hilos OS, las tareas CPU-bound pueden sufrir al competir entre sí. De hecho, el modelo actual es cooperativo: un hilo virtual no cede el CPU hasta que ejecuta una operación bloqueante. Esto significa que un bucle intenso sin bloqueos podría acaparar el hilo portador indefinidamente y bloquear otros hilos virtuales. Además, existen casos de hilos “fijados” (pinned): por ejemplo, si un hilo virtual está dentro de un bloque `synchronized` o ejecuta código nativo, el hilo portador quedará bloqueado hasta terminar esa operación. También hay retos prácticos: algunas librerías o APIs antiguas pueden no estar optimizadas para virtual threads (por ejemplo, no liberar correctamente el hilo portador en ciertos bloqueos), lo que puede causar incompatibilidades. En resumen, hay que evitar abusar: si todas las tareas son computacionales y no hacen I/O, se alcanzarán los límites de los hilos OS y no habrá ganancia.

## 4. Escenarios ideales de uso

Los hilos virtuales brillan en aplicaciones de alto rendimiento con muchas tareas concurrentes bloqueantes. Ejemplos típicos incluyen:

- **Servidores web/microservicios** donde cada petición abre conexiones I/O (bases de datos, servicios externos, archivos). Con hilos virtuales puede asignarse un hilo por solicitud sin miedo a agotar recursos.

- **Procesamiento de redes o APIs REST** que lanzan múltiples llamadas HTTP o consultas a otros servicios. Cada llamada bloqueante libera el hilo OS, permitiendo un paralelismo masivo.

- **Tareas batch o pipelines** donde se procesan muchas URLs, archivos o datos simultáneamente (p.ej. scraping de páginas, lectura de ficheros en paralelo). Nuestro ejemplo práctico de visitar 203 URLs para contar enlaces internos es justo un caso I/O-bound ideal.

- **Frameworks GUI o móviles** donde no se quiere congelar el hilo principal, pero tampoco recurrir a programación explícitamente asíncrona. Un hilo virtual puede encargarse de tareas de fondo sin más complicaciones.

En general, cualquier tarea que pase gran parte del tiempo esperando (I/O, sleep, locks de alta contención) puede aprovechar hilos virtuales para aumentar la concurrencia sin reescribir el código. En cambio, no convienen para cálculos prolongados puros (al sortear en CPU, sería mejor usar hilos de plataforma fijos o stream paralelos tradicionales).

## 5. Comparación con otros lenguajes y paradigmas concurrentes

El concepto de hilos ligeros tiene precedentes en otros lenguajes:

- **Go (Golang)** usa **goroutines**, que son también hilos de usuarios muy ligeros multiplexados en hilos SO. Ambos modelos comparten la idea de cientos o miles de corutinas ejecutándose. Sin embargo, un detalle clave es que Go implementa programación desprendida (preemptive): el runtime de Go puede interrumpir arbitrariamente una goroutine para programar otra. En Java Loom, el scheduling de hilos virtuales es cooperativo: un hilo virtual sólo cede el hilo portador cuando hace una operación bloqueante. Esto implica que un bucle sin bloqueos puede acaparar CPU indefinidamente en Java (en Go se solventa con preempción, incorporada desde Go 1.14). Aun así, conceptualmente ambos permiten simplificar concurrencia I/O-bound: como dice un autor, “Los hilos virtuales suenan muy parecido a las goroutines”, salvo ese detalle de scheduling.

- **Kotlin** ofrece **corutinas**, que son un mecanismo de suspensión/continuación más parecido a un marco de ejecución (requieren escribir `suspend` y usar `CoroutineScope`). Las corutinas de Kotlin brindan concurrencia estructurada y cancelaciones integradas y pueden adaptarse a múltiples entornos (JVM, Android, JavaScript, Native). Un análisis de la comunidad sugiere que corutinas están indicadas para sistemas altamente concurrentes y basados en eventos, donde se manejen patrones asincrónicos de forma nativa; mientras que los hilos virtuales permiten modernizar código Java clásico fácilmente (por ejemplo, “un hilo por solicitud” en servidores) sin cambiar a un modelo puramente reactivo. En otras palabras, las corutinas son un nivel de abstracción por encima de hilos, útiles especialmente en ecosistemas multiplataforma de Kotlin, mientras que los hilos virtuales son una evolución más directa del modelo de hilos de Java.

- Rust (y también C++) no tienen exactamente “hilos virtuales” en su librería estándar, pero suelen usar el paradigma async/await con tareas (“futuros”) que se ejecutan en un runtime (como Tokio). Es similar en propósito (multiplexar muchas tareas ligeras en pocos hilos), pero la diferencia es que en Rust esas tareas deben ser explícitamente asíncronas y devolverse en puntos de suspensión. No hay un equivalente transparente a un hilo por petición: el programador debe marcar funciones como `async` y usar `.await`. En cambio, Java Virtual Threads permiten seguir programando de forma imperativa sin cambiar a un estilo async.

En resumen, **Go, Kotlin y otros** proporcionan mecanismos parecidos para simplificar la concurrencia, cada uno con sus matices. Java Virtual Threads trae al ecosistema Java una solución nativa inspirada en goroutines/fibers: más fácil de integrar en código existente que migrar a corutinas o callbacks.

## 6. Opinión personal sobre su evolución futura

Los hilos virtuales representan un cambio de paradigma muy prometedor en el desarrollo concurrente en Java. Personalmente, considero que llegarán a ser la forma por defecto de manejar concurrencia I/O-bound en los próximos años. Problemas clásicos (como tener que usar modelos reactivos complejos para no agotar hilos) quedarán relegados en muchos escenarios. Probablemente veremos que frameworks servidores (servlets, RSocket, gRPC, etc.) adopten internamente hilos virtuales, simplificando la vida al programador. La concurrencia estructurada añadirá mayor robustez (p.ej. cancelar grupos de tareas fácilmente), lo cual dará pie a API de alto nivel más seguras. 

Sin embargo, es previsible que la adopción inicial sea gradual, pues el ecosistema Java es tradicionalmente conservador. Algunas bibliotecas y marcos deberán actualizarse para estar “virtual thread friendly” (p.ej. evitar bloqueos no detectados). Aun así, la mayoría de las tendencias señalan que los desarrolladores valorarán mucho la sencillez de usar un hilo por conexión en lugar de revertir toda la lógica a un estilo reactivo. En el largo plazo, estimo que el modelo Thread-per-Task con Loom podría volver mainstream en servidores Java, cambiando la forma de enseñar y escribir aplicaciones concurrentes. 

En resumen, el impacto futuro promete ser grande: hilos virtuales harán el desarrollo concurrente más directo en Java y permitirán aprovechar mejor el hardware (múltiples núcleos) sin sacrificios de legibilidad. Eso sí, siempre habrá que tener en cuenta las buenas prácticas (no abusar en tareas CPU-bound, manejar el flujo cooperativo, etc.) para evitar problemas de rendimiento.

## 7. Implementaciones en Java con hilos virtuales

A continuacion se plantea un problema, donde es posible ser resuelto por hilos virtuales:

- Dado un listado de URLs (links a páginas Web), se necesita visitar cada una de ellas para encontrar y contar cuantas otras URLs internas tiene la página Web, para finalmente almacenar en un nuevo archivo los resultados obtenidos. En el nuevo archivo se necesita almacenar al URL y la cantidad de URLs internas que esta tiene.

## 8. Conclusión