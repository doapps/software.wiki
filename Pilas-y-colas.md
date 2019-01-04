
----
# ¿Qué son las pilas o Stack?
Son estructura de datos lineales que funcionan bajo las filosofía LIFO(Last In - First Out)

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d1/Pila.svg/1200px-Pila.svg.png" width="400">

Usos de las pilas:

* Gestionar los fragments en Android
* Gestionar el llamado a funciones
* Evaluar expresiones algebraicas en notación postfija

**Notación postfija:**  1 5 2 * +

<img src="https://i.ibb.co/1JnMQTw/Screen-Shot-2019-01-04-at-11-38-16-AM.png" width="400">
<img src="https://i.ibb.co/Fw8W34z/Screen-Shot-2019-01-04-at-11-38-41-AM.png" width="400">

## Operaciones

* Apilar(PUSH)
* Desapilar(POP)
* Está vacía
* Está llena

## Implementación de la clase Pila en Python

    class Pila(object):
        def __init__(self):
            self.items = []

        def apilar(self, element):
            self.items.append(element)
    
        def desapilar(self):
            self.items.pop()
    
        def isEmpty(self):
            if len(self.items) > 0:
                return True
            else:
                return False

        def getLast(self):
            size = len(self.items)
            if (size > 0):
                return self.items[size - 1]
            else:
                return None
----
# ¿Qué son las colas o Queue?
Son estructura de datos lineales que funcionan bajo las filosofía LIFO(Last In - First Out)

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d1/Pila.svg/1200px-Pila.svg.png" width="400">

> Markdown is a lightweight markup language, originally created by John Gruber and Aaron Swartz allowing people "to write using an easy-to-read, easy-to-write plain text format, then convert it to structurally valid XHTML (or HTML)".

----
## usage
1. Write markdown text in this textarea.
2. Click 'HTML Preview' button.

----
## markdown quick reference
# headers

*emphasis*

**strong**

* list

>block quote

    code (4 spaces indent)
[links](http://wikipedia.org)

----
## changelog
* 17-Feb-2013 re-design

----
## thanks
* [markdown-js](https://github.com/evilstreak/markdown-js)
