
<img src="https://cdn-images-1.medium.com/fit/t/1600/480/1*9WMrngtXLr6Wo3HfU-LUsw.jpeg" width="100%"/>

## Descripción
Koin es un framework de inyección de dependencia, según el paradigma de inyección de dependencias señala que en lugar de que cada clase sea responsable de buscar sus dependencias, otra entidad será la encargada de proporcionarlas.

## Para que se uso

Para conseguir un código de calidad debemos seguir los principios [SOLID](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)). Entre ellos el primero, **“Single responsability”**, consiste en que cada elemento de nuestro código, sea una clase o un método, se encargue de una sola cosa y el quinto **“Dependency inversion”**, que permite que nuestras clases no dependan de los colaboradores sino de abstracciones de estos.

En el caso de Android según los principios **SOLID**, una [Actividad](https://developer.android.com/reference/android/app/Activity), un presentador o cualquier otra clase sobre la cual trabajemos no debería ser la encargada de instanciar las entidades que trabajan sobre ella misma.

Koin se utilizo con este fín, ya que esta biblioteca se encargue de ello, obteniendo así una mejor calidad de código y cumpliendo el primero y el quinto de los principios **SOLID**.

## Sitios oficiales

- :globe_with_meridians: [Pagina Web](https://insert-koin.io/)
- :octocat: [Github](https://github.com/InsertKoinIO/koin)

