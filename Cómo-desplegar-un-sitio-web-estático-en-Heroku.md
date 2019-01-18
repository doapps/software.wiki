Dado que Heroku no alberga sitios web estáticos lo que podemos hacer es crear una aplicación PHP que cargue los archivos html.

## Requisitos

- Se recomienda tener los archivos html en la raíz del proyecto y probar previamente si todos los archivos css, js o assets están correctamente direccionados.
- Se recomienda tener instalado **[Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)** y configurado con sus credenciales
- Tener una carpeta con el proyecto.

## Proceso de despliegue
Install the Heroku CLI
Download and install the Heroku CLI.

If you haven't already, log in to your Heroku account and follow the prompts to create a new SSH public key.

    $ heroku login
Clone the repository
Use Git to clone gestion-contratistas's source code to your local machine.

    $ heroku git:clone -a gestion-contratistas
    $ cd gestion-contratistas
Deploy your changes
Make some changes to the code you just cloned and deploy them to Heroku using Git.

    $ git add .
    $ git commit -am "make it better"
    $ git push heroku master

## Pasos

1. Add a file called *composer.json* to the root directory by running `touch composer.json`
2. Add a file called *index.php* to the root directory by running `touch index.php`
3. Rename the homepage (e.g. index.html) to *home.html*
4. In *index.php*, add the following line: `<?php include_once("home.html"); ?>`
5. In *composer.json*, add the following line: `{}`
6. Run `git push heroku master`

Done! Visit your deployed single-page website, hosted by Heroku (as a fake PHP app ☺).