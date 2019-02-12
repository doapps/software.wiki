<img src="https://cdn-images-1.medium.com/fit/t/1600/480/1*9WMrngtXLr6Wo3HfU-LUsw.jpeg" width="100%"/>

## Descripción
Koin es un framework de inyección de dependencia, según el paradigma de inyección de dependencias señala que en lugar de que cada clase sea responsable de buscar sus dependencias, otra entidad será la encargada de proporcionarlas.

## Para que se uso

Para conseguir un código de calidad debemos seguir los principios [SOLID](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)). Entre ellos el primero,**“Single responsability”**, consiste en que cada elemento de nuestro código, sea una clase o un método, se encargue de una sola cosa.

En el caso de Android según los principios **SOLID**, una [Actividad](https://developer.android.com/reference/android/app/Activity), un presentador o cualquier otra clase sobre la cual trabajemos no debería ser la encargada de instanciar las entidades que trabajan sobre ella misma.

Koin se utilizo con este fín, tener una mejor calidad de código haciendo que esta biblioteca se encargue de ello, cumpliendo así el primero de los principios **SOLID**.

Puedes encontrar la Documentación oficial [aquí](https://insert-koin.io/).