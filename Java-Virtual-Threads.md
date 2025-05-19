
Antes una breve descripción para definir el concepto de un hilo: es una secuencia de instrucciones que pueden ejecutarse independientemente dentro de un programa, lo que permite la multitarea simultánea. Practicamente es una unidad de ejecución, donde se usa cuando se necesita ejecutar más de una tarea a la vez para mejorar el rendimiento y el tiempo de ejecución general en un programa.

## 1. Descripción general de los hilos virtuales

En el mundo de la programación concurrente, la conmutación de contexto desempeña un papel crucial, con la llegada de los hilos virtuales o virtual threads, ofrecen ser una alternativa más eficiente a los modelos de subprocesos tradicionales, resultan ser una implementacion ligera de `java.lang.Thread` introducida por el Proyecto Loom en Java, que busaca simplificar la programacionconcurrente en Java; esto quiere decir que son una **nueva forma más liviana** de crear hilos en Java, están en vista previa desde Java 19 y se volvieron estándar a partir de Java 21. A diferencia de los hilos de plataforma tradicionales, un hilo virual no esta vinculado permanentemente a un hilo del sistema operativo, lo que es pesado y limitado, los hilos virtuales permiten reducir significativamente el esfuerzo de escribir y mantener aplicaciones concurrentes de alto rendimiento, facilitan el trabajo con concurrencia (varias tareas en paralelo), son ideales para aplicaciones que deben manejar muchas **conexiones simultáneas**, como servidores web o servicios que manejan muchas peticiones. 

## 2. Conceptos fundamentales

### 2.1 Carrier threads vs Virtual threads

### 2.2 Bloqueo y escalabilidad

### 2.3 Cambios y extensiones introducidas en Java

### 2.4 Concurrencia estructurada (Structured Concurrency)

## 3. Ventajas y desventajas de los hilos virtuales

## 4. Escenarios ideales de uso

## 5. Comparación con otros lenguajes y paradigmas concurrentes

## 6. Opinión personal sobre su evolución futura