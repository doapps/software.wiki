# Estructuras lineales
<img src="https://i.imgur.com/1DnO5xZ.png" width="100%"/>

Una estructura lineal de datos está conformada por ninguno, uno o varios elementos que tienen una relación de adyacencia ordenada donde existe un primer elemento, seguido de un segundo elemento y así sucesivamente hasta llegar al último.

Se caracterizan porque sus elementos están en secuencia, relacionados en forma lineal, uno luego del otro. Cada elemento de la estructura puede estar comformado por uno o varios sub-elementos o campos que pueden pertenecer a cualquier tipo de dato.

### Arreglos:
Un arreglo puede definirse como un grupo o una colección finita, homogénea y ordenada de elementos. Los arreglos pueden ser de los siguientes tipos:

**Arreglo unidimencional:**

Es un tipo de datos estructurado que está formado de una colección finita y ordenada de datos del mismo tipo. Es la estructura natural para modelar listas de elementos iguales. Están formados por un conjunto de elementos de un mismo tipo de datos que se almacenan bajo un mismo nombre, y se diferencian por la posición que tiene cada elemento dentro del arreglo de datos.

<img src="https://i.imgur.com/eqwXgyw.png" width="100%"/>

Para declarar un arreglo tiene que indicar su tipo, un nombre único y la cantidad de elementos que va a contener.

Algunos ejemplos en Java y Kotlin:

* **Java:**
```java
List<T> list = new ArrayList<T>();
int[] array = new int[]{1, 2, 3, 4, 5, 6, 7, 8, 9, 0};
```
* **Kotlin:**
```kotlin
val array = arrayOf<T>()
```

**Arreglo multidimensionales:**

Es un tipo de dato estructurado, que está compuesto por dimensiones. Para hacer referencia a cada componente del arreglo es necesario utilizar n índices, uno para cada dimensión. El término dimensión representa el número de índices utilizados para referirse a un elemento particular en el arreglo. Los arreglos de más de una dimensión se llaman arreglos multidimensionales.

<img src="https://i.imgur.com/zHoRoMf.png" width="100%"/>

### Fuentes:
* https://www.ecured.cu/Arreglos_(Informática)