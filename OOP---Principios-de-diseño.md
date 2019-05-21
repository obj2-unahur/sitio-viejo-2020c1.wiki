* # Encapsulate change
**_"Identificar las partes de la aplicación que varian de las que se mentienen constantes y encapsularlas"_**

Si se indentifica un comportamiento que cambia en cada requerimiento nuevo, el mismo tiene que ser extraído y separado del que no se modifica.
Así de simple como se ve, este principio de diseño es la base principal de la mayoría de los patrones de diseño.

* # Open-Closed 

_**"Clases deben estar abiertas para extensiones pero cerradas para cambios"**_

El objetivo es crear clases que se puedan extender fácilmente para incorporar nuevos comportamientos sin modificar el código existente.
Esto nos permite lograr diseños que sean mas resilientes a cambios necesarios para satisfacer nuevos requerimientos.

Si bien parece contradictorio, hay técnicas que nos permiten lograr que una clase sea cerrada para modificaciones pero abierta para extensiones.

* # Single responsability

**_"Una clase debe tener un solo motivo para cambiar"_**

Cada responsabilidad en una clase es un area potencial de cambio. Mas de una responsabilidad implica mas de una posibilidad de cambio.
Este principio nos guía a que nuestras clases tenga una sola responsabilidad.




Hay que tener cuidado cuando elegimos las areas de código que necesitan ser extendidas: aplicar este principio a todas la areas de tu código va a generar es totalmente innecesario y puede llevar a un código complejo y difícil de entender. 