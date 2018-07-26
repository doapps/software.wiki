<img height="150"  src="https://k62.kn3.net/8/E/0/1/D/C/14D.png">

## MALLA CURRICULAR INGENIERÍA DE SOFTWARE 

### CICLO I

#### Competencias

- Disciplina
- Trabajo en equipo

#### Contenido

1. Buenas prácticas para el versionamiento del código

| Tema |
| ------ |
| Buenas prácticas al realizar commits |
| Resolución de conflictos, git reset, git rebase, git stash, git fetch |
| Comandos git para análisis y evaluación, git diff, git tag, git tree, git grep, git checkout |
| Flujo de trabajo al usar git, git flow, github flow, .. |

2. Documentación de código

| Tema |
| ------ |
| Revisión por pares |
| Comentarios en el código |
| Naming convention |

### CICLO I

#### Competencias

- Conocimiento de base teórica
- Razonamiento cuantitativo
- Uso de técnicas y herramientas

#### Contenido

1. Buenas prácticas para el versionamiento del código

| Tema |
| ------ |
| Buenas prácticas al realizar commits |
| Resolución de conflictos, git reset, git rebase, git stash, git fetch |
| Comandos git para análisis y evaluación, git diff, git tag, git tree, git grep, git checkout |
| Flujo de trabajo al usar git, git flow, github flow, .. |

2. Documentación de código

| Tema |
| ------ |
| Revisión por pares |
| Comentarios en el código |
| Naming convention |

---- 

Hystrix does this by:
* Wrapping all calls to external systems (or &ldquo;dependencies&rdquo;) in a `HystrixCommand` or `HystrixObservableCommand` object which typically executes within a separate thread (this is an example of the [command pattern](http://en.wikipedia.org/wiki/Command_pattern)).
* Timing-out calls that take longer than thresholds you define. There is a default, but for most dependencies you custom-set these timeouts by means of &ldquo;properties&rdquo; so that they are slightly higher than the measured 99.5<sup>th</sup> percentile performance for each dependency.
* Maintaining a small thread-pool (or semaphore) for each dependency; if it becomes full, requests destined for that dependency will be immediately rejected instead of queued up.
* Measuring successes, failures (exceptions thrown by client), timeouts, and thread rejections.
* Tripping a circuit-breaker to stop all requests to a particular service for a period of time, either manually or automatically if the error percentage for the service passes a threshold.
* Performing fallback logic when a request fails, is rejected, times-out, or short-circuits.
* Monitoring metrics and configuration changes in near real-time.

When you use Hystrix to wrap each underlying dependency, the architecture as shown in diagrams above changes to resemble the following diagram. Each dependency is isolated from one other, restricted in the resources it can saturate when latency occurs, and covered in fallback logic that decides what response to make when any type of failure occurs in the dependency:

[[images/soa-4-isolation-640.png]]

Learn more about [[How It Works]] and [[How To Use]].