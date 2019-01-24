GRAFOS

Imágen de referencia: https://labs.vmware.com/wp-content/uploads/2013/06/VMW-DGRM-CRITICALITY-PATTERNS-IN-DIRECTED-GRAPH-102.png

## ¿Qué es? 
Una estructura de datos abstracto.
Recordar que el concepto de grafos viene de las matemáticas.
Es una estructura 

¿Un arbol es un grafo?
Un árbol es un tipo de grafo simple, conexo y sin ciclos

## ¿Cuál es la importancia?
A diferencia de los árboles, los grafos son una estructura de datos más flexible.
Tiene multiples aplicaciones a problemas computacionales y reales:

- Mapas
Representar las rutas y mapear el congestionamiento.

- Redes sociales
Para manejar la relación de amistad entre personas y la recomendación de nuevos amigos.

- Base de datos NoSQL
Para aplicaciones donde la data se tenga que almacenar bajo el concepto de grafos existen soluciones como https://neo4j.com/

- IA


## Representación de grafos
Hay 3 formas conocidad para representar grafos:
- Usando matriz de adyacencia
- Usando listas enlazadas

## Terminología

- Vértice: es la unidad fundamental del grafo, también llamado **nodo**.
- Aristas: es la relación entre vértices, también llamado **arcos** pueden ser unidireccionales o bidireccionales.
- Ponderación: es el valor asociado a una arista, generalmente es el coste de ir de un vértice a otro.

Casos particulares

- Bucle: una arista que relaciona el nodo consigo mismo.
- Aristas paralelas: son aristas que relacionan el mismo par de vértices.


## Implementación y métodos

- Grafo()
- agregarVertice()
- agregarArista()

## Tipos de grafos

No dirigido
Las aristas no tienen dirección definida.


Dirigido
Las aristas o arcos tienen dirección, es decir tienen origen y destino. su representación es en forma de flecha.

Mixtos
Son grafos que tienen aristas dirigidas y no dirigidas.

## Representación




## Matriz de adyacencia

Una forma de implementar un grafo es haciendo uso de matrices bidimensionales.
Si construimos la matriz de adyacencia podemos tener el grado de los vértices a manera sencilla.

Ejemplo: 
https://upload.wikimedia.org/wikipedia/commons/f/f9/Matriz_de_adyacencia.jpg

http://1.bp.blogspot.com/_GGEsIjhj-Ro/S--QDhMNeHI/AAAAAAAAADI/6t1bWnnBQq4/s1600/Matriz+Adyacentes.jpg

https://i.ibb.co/WP8jV4G/Screen-Shot-2019-01-17-at-4-01-15-PM.png
https://i.ibb.co/GpFMcVk/Screen-Shot-2019-01-17-at-4-01-56-PM.png

## Lista de adyacencia

Es una representación más eficiente si hablamos de espacio.
También nos permite listar las conexiones de vértices de manera directa.

https://upload.wikimedia.org/wikipedia/commons/6/6f/Listas_de_adyacencia.jpg

## Herramientas online

https://visualgo.net/el/graphds


## Fuentes
http://interactivepython.org/runestone/static/pythoned/Graphs/Objetivos.html
# por revisar
http://interactivepython.org/runestone/static/pythoned/Graphs/Objetivos.html
https://planetachatbot.com/encontrando-caminos-%C3%B3ptimos-con-grafos-en-python-b0f62df42e5c
http://micaminomaster.com.co/grafo-algoritmo/todo-trabajar-grafos-python/
http://micaminomaster.com.co/grafo-algoritmo/grafos-dinamicos-python/
http://micaminomaster.com.co/grafo-algoritmo/dijkstra-floyd-warshall-python/
http://eenube.com/index.php/matematicas/matematicas-discretas/98-transformar-datos-en-grafos-con-python
http://index-of.es/Miscellanous/Data%20Structures%20Using%20C,%202nd%20edition.pdf
https://dev.to/mxl/dijkstras-algorithm-in-python-algorithms-for-beginners-dkc
# DEMO

https://gist.github.com/jnolascob/d63e31da2ff65f1404ed1a507eabc0f1