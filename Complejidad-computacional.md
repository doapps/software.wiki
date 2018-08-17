![Banner](http://www.devopstechlab.com/wp-content/uploads/2018/01/git-banner-1-1500x430.jpg)

## Contenidos

1.  <a  href="#introduction">¿Por qué realizar commits?</a>
2.  <a  href="#tips">Recomendaciones</a>
3.  <a  href="#basic-commands">Comandos básicos</a>
4.  <a  href="#bonus-track">Bonus track</a>

  
<a  name="introduction" />

## Complejidad computacional

- Se centra en la clasificación de los problemas computacionales de acuerdo a su dificulta
- La complejidad se mide en relación al tiempo(procesamiento) y espacio(memoria).
  
<a  name="tips" />

## Clasificación de problemas

P
Los problemas clase P son aquellos que pueden ser abordados durante la práctica y tratados mediante el uso de una máquina determinista en tiempo polinómico

NP
problemas intratables
Esta característica lleva a un método de resolución no determinista consistente en aplicar heurísticos para obtener soluciones hipotéticas que se van desestimando (o aceptando) a ritmo polinómico.

NP Completos
no cuentan con un algoritmo capaz de darles solución

Fuente: https://pjflores1987.wordpress.com/2012/06/20/complejidad-computacional/


<a  name="basic-commands" />

## Comandos básicos
Cuándo el mensaje del commit no es lo suficiente para describir el motivo y los cambios realizados se puede optar por agregar una descripción al commit.

Usar el siguiente comando:

```
git commit -m ‘mensaje’ -m ‘descripcion’
```

Para listar los commits pendientes por subir:

```
git log origin/develop..develop
git log origin/master..HEAD
```

Para listar los commits ya subidos:

```
git log origin/develop
```

<a  name="bonus-track" />

## Bonus track

Si realizas cambios en la rama master y cambias de rama sin hacer commits heredas esos cambios pendientes de commitear.

Si haces un commit en cualquiera de las ramas los cambios pendientes desaparecen de todas las ramas y el commit solo le pertenece a la rama en donde se realizó el commit.
  
## Fuentes

 - [https://github.com/erlang/otp/wiki/writing-good-commit-messages](https://github.com/erlang/otp/wiki/writing-good-commit-messages)

- [https://www.atlassian.com/git/tutorials](https://www.atlassian.com/git/tutorials)

## Fuentes para siguiente clase
- https://es.slideshare.net/joemmanuel/complejidad-computacional
- https://elisa.dyndns-web.com/teaching/aa/pdf/aa.pdf
