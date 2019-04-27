
<img src="https://wac-cdn.atlassian.com/dam/jcr:61ccc620-5249-4338-be66-94d563f2843c/05%20(2).svg?cdnVersion=lf">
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

### 1. Instalar Gitflow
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

### 2. Inicializar Gitflow
Una vez situado en la carpeta de tu proyecto puedes iniciar usando este comando:
```
git flow init
```
A continuación se mostrará un mensaje donde te preguntará cuales serán los nombres de las ramas **develop**, **feature**, **release**, **hotfix** y **support**, en nuestro caso le daremos tecla enter consecutivamente para dejar el nombre de las ramas por defecto.

Una vez inicializado git flow te posicionará automáticamente en la rama **develop** y a partir de aquí ya puedes crear tus features para trabajar.


<p align="center">
  <img src="https://leanpub.com/site_images/git-flow/git-workflow-release-cycle-1historical.png">
</p>

### 3. Manejo de features

Un feature puede estar asociado a alguna funcionalidad que definas y que estés dispuesto de desarrollar hasta completarlo en un corto plazo.

Crear un feature
```
git flow feature start <name>
```

Una vez creado el feature ya puedes codificar y generar commits a medida que desarrollas.

Si no usas este comando todo el trabajo desarrollado estará en tu ambiente local.

Cuando finalices el desarrollo de tu feature ya puedes finalizarlo con el siguiente comando:
```
git flow feature finish <name>
```

Si el feature toma más tiempo y deseas seguir desarrollando desde otra pc o deseas que alguien continue con tu feature tienes la opción de publicar tu feature de forma remota, el comando es el siguiente:

Pushear tus cambios al repositorio remoto:
```
git flow feature publish <name>
```

Pullear tus cambios desde el repositorio remoto:
```
git flow feature pull <remote> <name>
```

<p align="center">
  <img src="https://leanpub.com/site_images/git-flow/git-workflow-release-cycle-2feature.png">
</p>

### 4. Publicar un release

Cuando los features que comprenden una versión estable lista para ser desplegada o publicada están listos procedemos a crear un release.

```
git flow release start <release>
```
<release> = 'v1.0.0'

Si el release necesita revisión o alguna integración previa y se trabajará en remoto puedes usar el comando
```
git flow release publish <release>
```

Si estas listo para publicar el realease:
```
git flow release finish <release>
```
Para finalizar la publicación:
```
git push origin --tags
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