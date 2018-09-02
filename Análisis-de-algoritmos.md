![Banner](https://lizardorodriguez.files.wordpress.com/2012/06/algo-1.png)

## Contenidos

1.  <a  href="#introduccion">¿Qué es un algoritmo?</a>
2.  <a  href="#eficiencia">Eficiencia algorítmica</a>
3.  <a  href="#notacion">Notación 'Big Oh'</a>
4.  <a  href="#ejemplos">Ejemplos</a>
5.  <a  href="#conclusiones">Conclusiones</a>

<a  name="introduction" />

## ¿Que es un algoritmo?

- Es un conjunto ordenado de instrucciones bien definidas, inámbiguas y finitas que permite resolver un determinado problema computacional.
- Corolario: Un problema computacional puede ser resuelto por diversos (infinitos) algoritmos.

Ejercicio: Select sort (Ordenamiento por selección)

<a  name="eficiencia" />

## Eficiencia algoritmica

Diseñar **buenos algoritmos** (soluciones) para resolver determinados problemas.

**¿Cómo se mide un algoritmo?**

Una manera objetiva de determinar que tan "bueno" es un algoritmo es por medio del número de **operaciones básicas** que este debe realizar para resolver un problema cuyo tamaño tiene una entrada (n).

**¿Qué es una operación básica?**

Es cualquier operación que tenga que hacer el computador.

**Ejemplo:** Una asignación, una suma, una lectura, etc.

<a  name="notacion" />

## Notación 'Big Oh'

<img src="https://2.bp.blogspot.com/-lwiXSsJzeVc/WGJrqpNp_QI/AAAAAAAAO10/uBdjjqCnzXsw_MQ_TALjZieaPSi2dZu_gCLcB/s1600/computability-tractable-intractable-and-noncomputable-function-9-638.jpeg" width="400">

- Considerar el peor escenario
- Realizar un análisis asintótico (enfocarse en valores grandes de n).
- No prestar atención a términos constantes o de orden menor.

**Ejemplo:** Bubble sort (Ordenamiento por burbuja)

<a  name="ejemplos" />

## Ejemplos

**Ejemplo 1**

    for(int i=0; i<n; i++){
    }

Las operaciones básicas son:
- 1 -> asignación
- n+1 -> comparaciones
- n -> incrementos

    1 + n + 1 + n   = 2n + 2

    **Complejidad:** 2n+2

    **Orden:** O(n)

**Ejemplo 2**

    int c = 0;
    for(int i=0; i<n; i++){
      for(int k=0; k<n; k++){
      c++;
      } 
    }

Las operaciones básicas son:
- 1 -> asignación
- 2n+2 -> 1er. for
- n(2n+2) -> 2do. for
- 1*n*n -> incremento

    1 + 2n + 2 + n(2n + 2) + 1*n*n   = 3n^2 + 4n + 3

    **Complejidad:** 3n^2 + 4n + 3

    **Orden:** O(n^2)