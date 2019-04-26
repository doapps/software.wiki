<p align="center">
  <img src="http://mkkr.biz/wp-content/uploads/git-busy-coding-or-git-busy-dying-sureshs-site-git-flow-diagram.png">
</p>

## ¿Que es Gitflow?
Gitflow Workflow es un diseño de flujo de trabajo de Git que fue publicado y popularizado por  Vincent Driessen en nvie . El flujo de trabajo de Gitflow define un modelo de ramificación estricto diseñado en torno a la versión del proyecto. Esto proporciona un marco robusto para la gestión de proyectos más grandes.

El proyecto original de Vincent Driessen pueden encontrarlo [aquí](https://github.com/nvie/gitflow) sin embargo no viene recibiendo mantenimiento desde el 2011.
Una alternativa igual de buena es el proyecto de Peter van der Does, que pueden encontrar [aquí](https://github.com/petervanderdoes/gitflow-avh) que hasta el 2019 vienen recibiendo mejoras y actualizaciones.

## ¿Porque usar Gitflow?

Por los siguientes motivos:

1. Desarrollo Paralelo
2. Colaboración
3. Área de puesta en escena de la versión
4. Soporte para reparaciones de emergencia

## Como usar GitFlow paso a paso

### 1- Instalar Gitflow
Para instalar gitflow en mac usar el siguiente comando:

- En macOS
```
$ brew install git-flow-avh
```

- En Linux
```
$ apt-get install git-flow
```

- En Windows revisar [aquí](https://github.com/petervanderdoes/gitflow-avh/wiki/Installing-on-Windows)

### 2- Ejecutar Gitflow
El comando para ejecutar GitFlow para mac y Windows es el siguiente:
```
git flow init
```
De pedirá que generes las ramas develop,feature,reléase,hotflix,support mostrando el siguiente mensaje:
```
$ git flow init


Initialized empty Git repository in ~/project/.git/
No branches exist yet. Base branches must be created now.
Branch name for production releases: [master]
Branch name for "next release" development: [develop]


How to name your supporting branch prefixes?
Feature branches? [feature/]
Release branches? [release/]
Hotfix branches? [hotfix/]
Support branches? [support/]
Version tag prefix? []


$ git branch
* develop
 master
```
<p align="center">
  <img src="https://leanpub.com/site_images/git-flow/git-workflow-release-cycle-1historical.png">
</p>

### 3- Crear , publicar , bajar commits y finalizar feature

El comando para generar un feautre es:

```
git flow feature start <name>
```

<p align="center">
  <img src="https://leanpub.com/site_images/git-flow/git-workflow-release-cycle-2feature.png">
</p>

Para bajar commits se utliza el siguiente comando:
```
git flow feature pull <remote> <name>
```
Para publicar se utiliza el siguiente comando:
```
git flow feature publish <name>
```
Para finalizarlo se utiliza el siguiente comando:
```
git flow feature finish <name>
```

#Tutorial:

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/BYrt6luynCI/0.jpg)](https://www.youtube.com/watch?v=BYrt6luynCI)

```
git push origin --all --follow-tags
```
# Fuentes :
* [https://nvie.com/posts/a-successful-git-branching-model/](https://nvie.com/posts/a-successful-git-branching-model/)
* [https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
* [https://datasift.github.io/gitflow/IntroducingGitFlow.html](https://datasift.github.io/gitflow/IntroducingGitFlow.html)
* [https://github.com/doapps/software/wiki/Buenas-pr%C3%A1cticas-al-realizar-commits](https://github.com/doapps/software/wiki/Buenas-pr%C3%A1cticas-al-realizar-commits)
* [https://www.youtube.com/watch?v=BYrt6luynCI](https://www.youtube.com/watch?v=BYrt6luynCI)