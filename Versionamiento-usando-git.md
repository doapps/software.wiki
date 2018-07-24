## Contenidos
1. <a href="#introduction">¿Por qué realizar commits?</a>
2. <a href="#tips">Recomendaciones</a>
3. <a href="#basic-commands">Comandos básicos</a>
4. <a href="#bonus-track">Bonus track</a>

<a name="introduction" />

## ¿Por qué utilizar commits?
- Para realizar un correcto control de cambios, registrando commit cada vez exista un progreso en el desarrollo
- Para que el equipo de desarrollo pueda realizar revisiones efectivas
- Para identificar los pases a producción(tags)

En DoApps tenemos un listado de buenas prácticas a considerar a la hora de realizar commits, las puedes revisar [aquí](https://github.com/doapps/git/wiki/Commits).

<a name="tips" />

## Recomendaciones

Consejos puntuales a la hora de trabajar con commits:
No finalizar los títulos con un punto
Para identificar los lanzamientos
Usar un modo imperativo al nombrar al commit.
Siempre iniciar con mayúscula 
Si necesitan ver los commits de forma compacta pueden usar el siguiente comando:
git log --oneline
git shortlog


```java
public class CommandHelloWorld extends HystrixCommand<String> {

    private final String name;

    public CommandHelloWorld(String name) {
        super(HystrixCommandGroupKey.Factory.asKey("ExampleGroup"));
        this.name = name;
    }

    @Override
    protected String run() {
        // a real example would do work like a network call here
        return "Hello " + name + "!";
    }
}
```
[View Source](../blob/master/hystrix-examples/src/main/java/com/netflix/hystrix/examples/basic/CommandHelloWorld.java)

This command could be used like this:

```java
String s = new CommandHelloWorld("Bob").execute();
Future<String> s = new CommandHelloWorld("Bob").queue();
Observable<String> s = new CommandHelloWorld("Bob").observe();
```

More examples and information can be found in the [[How To Use]] section.

Example source code can be found in the [hystrix-examples](../tree/master/hystrix-examples/src/main/java/com/netflix/hystrix/examples) module.

<a name="basic-commands" />

## Comandos básicos

To checkout the source and build:

```
$ git clone git@github.com:Netflix/Hystrix.git
$ cd Hystrix/
$ ./gradlew build
```

<a name="bonus-track" />

## Bonus track

To checkout the source and build:

```
$ git clone git@github.com:Netflix/Hystrix.git
$ cd Hystrix/
$ ./gradlew build
```

To do a clean build:

```
$ ./gradlew clean build
```

A build should look like this:

```
$ ./gradlew build
:hystrix-core:compileJava
:hystrix-core:processResources UP-TO-DATE
:hystrix-core:classes
:hystrix-core:jar
:hystrix-core:sourcesJar
:hystrix-core:signArchives SKIPPED
:hystrix-core:assemble
:hystrix-core:licenseMain UP-TO-DATE
:hystrix-core:licenseTest UP-TO-DATE
:hystrix-core:compileTestJava
:hystrix-core:processTestResources UP-TO-DATE
:hystrix-core:testClasses
:hystrix-core:test
:hystrix-core:check
:hystrix-core:build
:hystrix-examples:compileJava
:hystrix-examples:processResources UP-TO-DATE
:hystrix-examples:classes
:hystrix-examples:jar
:hystrix-examples:sourcesJar
:hystrix-examples:signArchives SKIPPED
:hystrix-examples:assemble
:hystrix-examples:licenseMain UP-TO-DATE
:hystrix-examples:licenseTest UP-TO-DATE
:hystrix-examples:compileTestJava
:hystrix-examples:processTestResources UP-TO-DATE
:hystrix-examples:testClasses
:hystrix-examples:test
:hystrix-examples:check
:hystrix-examples:build

BUILD SUCCESSFUL

Total time: 30.758 secs
```

On a clean build you will see the unit tests be run and look something like this:

```
> Building > :hystrix-core:test > 147 tests completed
```