# Patrones de diseño

Los patrones de diseño son unas técnicas para resolver problemas comunes en el desarrollo de software y otros ámbitos referentes al diseño de interacción o interfaces.

Un patrón de diseño resulta ser una solución a un problema de diseño. Para que una solución sea considerada un patrón debe poseer ciertas características. Una de ellas es que debe haber comprobado su efectividad resolviendo problemas similares en ocasiones anteriores. Otra es que debe ser reutilizable, lo que significa que es aplicable a diferentes problemas de diseño en distintas circunstancias.

Existen 3 categorias principales:

- [Patrones de arquitectura](#patrones-de-arquitectura)
  * [Decorator](#decorator)
    + [Ejemplos](#ejemplos)

- [Patrones de comportamiento](#patrones-de-comportamiento)
  * [Strategy](#strategy)
    + [Ejemplos](#ejemplos-1)
  * [Template Method](#template-method)
    + [Ejemplos](#ejemplos-2)
  * [Observer](#observer)

## Patrones de arquitectura

### Decorator

El patrón Decorator responde a la necesidad de añadir dinámicamente funcionalidad a un Objeto. Esto nos permite no tener que crear sucesivas clases que hereden de la primera incorporando la nueva funcionalidad, sino otras que la implementan y se asocian a la primera.

[[https://github.com/obj2-unahur/obj2-unahur.github.io/blob/master/images/decorator_pattern_uml_diagram.jpg|alt=octocat]]

#### Ejemplos
* Ejercicio restaurante [Solución restaurante](https://github.com/obj2-unahur/pumper-nic/tree/completo)

## Patrones de comportamiento

### Strategy

El patrón Strategy es un patrón de diseño para el desarrollo de software. Se clasifica como patrón de comportamiento porque determina cómo se debe realizar el intercambio de mensajes entre diferentes objetos para resolver una tarea. El patrón estrategia permite mantener un conjunto de algoritmos de entre los cuales el objeto cliente puede elegir aquel que le conviene e intercambiarlo dinámicamente según sus necesidades.

[[https://github.com/obj2-unahur/obj2-unahur.github.io/blob/master/images/strategy_pattern_uml_diagram.jpg|alt=octocat]]

#### Ejemplos
* [Simulador Autos](https://github.com/obj2-unahur/simulador-autos/tree/completo)

### Template Method

En ingeniería de software, el patrón de método de la plantilla es un patrón de diseño de comportamiento que define el esqueleto de programa de un algoritmo en un método, llamado método de plantilla, el cual difiere algunos pasos a las subclases.1​ Permite redefinir ciertos pasos seguros de un algoritmo sin cambiar la estructura del algoritmo.

[[https://github.com/obj2-unahur/obj2-unahur.github.io/blob/master/images/template_pattern_uml_diagram.jpg|alt=octocat]]

#### Ejemplos
* [Simulador Autos](https://github.com/obj2-unahur/restaurante/tree/completo)

### Observer

Observer es un patrón de diseño de software que define una dependencia del tipo uno a muchos entre objetos, de manera que cuando uno de los objetos cambia su estado, notifica este cambio a todos los dependientes.
Este patrón también se conoce como el patrón de publicación-inscripción o modelo-patrón. Estos nombres sugieren las ideas básicas del patrón, que son: el objeto de datos, que se le puede llamar Sujeto a partir de ahora, contiene atributos mediante los cuales cualquier objeto observador o vista se puede suscribir a él pasándole una referencia a sí mismo. El Sujeto mantiene así una lista de las referencias a sus observadores. Los observadores a su vez están obligados a implementar unos métodos determinados mediante los cuales el Sujeto es capaz de notificar a sus observadores suscritos los cambios que sufre para que todos ellos tengan la oportunidad de refrescar el contenido representado. De manera que cuando se produce un cambio en el Sujeto, ejecutado, por ejemplo, por alguno de los observadores, el objeto de datos puede recorrer la lista de observadores avisando a cada uno. Este patrón suele utilizarse en los entornos de trabajo de interfaces gráficas orientados a objetos, en los que la forma de capturar los eventos es suscribir listeners a los objetos que pueden disparar eventos.

El patrón observador es la clave del patrón de arquitectura Modelo Vista Controlador (MVC).