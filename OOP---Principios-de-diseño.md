* # Open-Closed 

Clases deben estar abiertas para extensiones pero cerradas para cambios. El objetivo es crear clases que se puedan extender fácilmente para incorporar nuevos comportamientos sin modificar el código existente.
Esto nos permite lograr diseños que sean mas resilientes a cambios necesarios para satisfacer nuevos requerimientos.

Si bien parece contradictorio, hay técnicas que nos permiten lograr que una clase sea cerrada para modificaciones pero abierta para extensiones.

Hay que tener cuidado cuando elegimos las areas de código que necesitan ser extendidas: aplicar este principio a todas la areas de tu código va a generar es totalmente innecesario y puede llevar a un código complejo y difícil de entender. 