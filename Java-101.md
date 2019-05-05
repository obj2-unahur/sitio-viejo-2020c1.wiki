# Introducción al lenguaje Java

El siguiente resumen es una introducción al lenguaje java para, pero no sustituye la consulta propia a Internet, libros y apuntes.

## Clases

### Definición

```java
package com.example.demo;

import java.util.ArrayList;
import java.util.List;

public class Persona {

    private String nombre;
    private List<Persona> amigos;
    private int edad;

    public Persona(String nombre, int edad) {
        this.nombre = nombre;
        this.edad = edad;
        this.amigos = new ArrayList<>();
    }

    public void agregarAmigo(Persona amigo) {
        amigos.add(amigo);
    }

    public void agregarAmigo(List<Persona> amigos) {
        amigos.addAll(amigos);
    }

    public void envejecer() {
        this.edad++;
    }

    public String getNombre() {
        return nombre;
    }

    public List<Persona> getAmigos() {
        return amigos;
    }

    public int getEdad() {
        return edad;
    }

    @Override
    public String toString() {
        final StringBuffer sb = new StringBuffer("Persona{");
        sb.append("nombre='").append(nombre).append('\'');
        sb.append(", edad=").append(edad);
        sb.append('}');
        return sb.toString();
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Persona persona = (Persona) o;
        return getEdad() == persona.getEdad() &&
                getNombre().equals(persona.getNombre());
    }

    @Override
    public int hashCode() {
        return Objects.hash(getNombre(), getEdad());
    }
}
```

## Coleccciones

#### Operaciones sobre las colecciones

* **forEach**

Ejecuta una acción sobre cada uno de los elementos de la colección.

```
   personas.forEach(p -> p.envejecer());
```

* **add**

Agrega un objeto a una colección. Si es una lista, lo agrega al final. Si la colección es un conjunto y el objeto ya está en el conjunto, entonces no hace nada

```
   Persona lorena = new Persona ("Lorena",21);
   personas.add(lorena);
```
* **addAll**

Agrega todos los elementos de la colección pasada por parámetro a la colección que recibe el mensaje

```
   personas.addAll(personas2);
```
* **remove**

Quita un objeto de la colección. Si la colección es una lista, elimina el primer objeto igual que encuentra.

```
   personas.remove(roman);
```
* **removeAll**

Quita todos los elementos de la colección pasada como parámetro que estén en la que recibe el mensaje

```
   personas.removeAll(personas2);
```
* **clear**

Quita todos los elementos de la colección. La colección queda vacía

```
   personas.clear();
```
## Consultas para Collection

* **size()**

Devuelve la cantidad de elementos de la colección.

```
   personas.size()
```
* **isEmpty()**

Devuelve `true` si la colección no tiene elementos

```
   personas.isEmpty()
```
* **constains()**

Devuelve `true` si el objeto pasado por parámetro está en la colección.

```
   personas.contains(sebastian)
```
* **frequency()**

Devuelve la cantidad de veces que unvobjeto se encuentra en la colección

```
   Collections.frequency(personas, natalia)
```
* **frequency()**

Devuelve una nueva colección con los elementos pertenecientes a dos colecciones pasadas como parámetros.
Hay que declarar que tipo de colección resultante se quiere obtener

```
   Stream.concat(personas.stream(),personas2.stream())
         .collect(Collectors.toSet())
```
* **equals()**

Devuelve true si ambas colecciones tienen los mismos elementos. Si es una lista también se fija que estén en el mismo orden

```
   personas.equals(personas1)
```
* **map()**

Devuelve una lista con el resultado de aplicar una transformación a cada elemento de la colección

```
   personas.stream()
           .map(p -> p.edad() )
           .collect(Collectors.toSet());
```
* **filter()**

Devuelve una nueva colección con todos los objetos en la colección original que cumplen con una condición
```
   personas.stream()
   .filter(p -> p.edad() < 18)
   .collect(Collectors.toSet());
```
* **count()**

Devuelve la cantidad de elementos de la colección que cumplen una condición
```
   personas.stream()
   .filter(p -> p.edad() < 18)
   .count();
```
* **max()**

Devuelve un elemento de la colección que es el mayor según la ordenación dada

```
   personas.stream()
   .max (Comparator.comparing(p -> p.edad()))
   .get();
```
* **min()**

Devuelve un elemento de la colección que es el menor según la ordenación dada
```
   personas.stream()
   .min (Comparator.comparing(p -> p.edad()))
   .get();
```
* **sum()**

Devuelve la suma de la transformación de cada uno de los elementos de la colección
```
   personas. sum {p => p.edad()} personas.stream()
   .mapToInt(p -> p.edad())
   .sum();
```
* **anyMatch()**

Devuelve true si hay algún objeto en la colección que cumple con la condición dada

```
   personas.stream()
   .anyMatch( p -> p.nombre() == "Juan");
```
* **allMatch()**

Devuelve true si todos los objetos en la colección cumplen con la condición dada

```
   personas.stream()
   .allMatch( p -> p.edad() > 5);
```
* **findAny()**

Devuelve un objeto de la colección que cumple con la condición dada. Si no encuentra lanza error

```
   personas. find {p => p.edad()==18)} personas.stream()
   .filter( p -> p.edad() == 18)
   .findAny()
   .get();
```
Devuelve un objeto de la colección que cumple con la condición dada. Si no hay ninguno devuelve el objeto especificado
```
personas.stream()
.filter( p -> p.edad() == 80)
.findAny()
.orElse(cristina);
```
* **flatMap()**

Dada una colección de cuyos elementos se puede producir una nueva subcolección de elementos, devuelve
una colección con los elementos de las subcolecciones

```
   personas2.stream()
   .map ( p -> p.amigos())
   .flatMap(l -> l.stream())
   .collect(Collectors.toSet());
```
## Operaciones particulares de `List`
* **get()**

Devuelve el primer elemento de la lista
```
   natalia.amigos().get(0)
```
Devuelve el último elemento de la lista
```
   natalia.amigos().get(natalia.amigos().size()-1)
```
Devuelve el elemento ubicado en la posición n-esima de la lista. El primer elemento está en la posición 0.
```
   natalia.amigos().get(1)
```
* **sublist()**

Devuelve la sub lista entre una posición inicial y una final. En Java la posición final no es inclusiva

```
natalia.amigos(). subList (1,2) natalia.amigos().subList(1,3)
```
Devuelve una sublista con los primeros n elementos de la lista
```
   natalia.amigos().subList(0,2)
```
Devuelve una sublista sin los primeros n elementos de la lista
```
   natalia.amigos().subList(2,natalia.amigos().size())
```
* **sorted()**

Devuelve una lista con los mismos elementos que la original, pero en el orden inverso
```
   natalia.amigos.stream()
                .sorted(Comparator.reverseOrder())
                .collect(Collectors.toList())
```
Dada una lista, devuelve una nueva lista con los elementos ordenados. Se especifica el orden por medio de una
expresión lamba de dos parámetros que indica cuando un elemento es menor que otro
```
   natalia.amigos().stream()
      .sorted((p1,p2)->Integer.compare(p1.edad(),p2.edad()))
      .collect(Collectors.toList());
```
## Operaciones sobre `Set``

* **retainAll()**

Devuelve un nuevo conjunto con los elementos que están coincidentes de ambos conjuntos

```
   Set<Persona> s = new HashSet<Persona>(personas);
   s.retainAll(personas2);
```
* **removeAll()**

Devuelve un conjunto con todos los elementos del receptor salvo aquellos que estén en el pasado por parámetro

```
   Set<Persona> s = new HashSet<Persona>(personas);
   s.removeAll(personas2);
```

