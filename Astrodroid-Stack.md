#Astrodroid Stack

Esta stack o pila contiene los paquetes fundamentales para el funcionamiento del Astromech. Tenemos los siguientes nodos:

* _AstrodroidInitialNode_ - es el nodo que se encarga de inicializar el resto de los nodos, además, realiza un chequeo de todas las comunicaciones, se ejecuta, tras escribir  `roscore` en un Terminal, usando el comando:

>`rosrun AstrodroidInitialNode --model BB` para el caso de los modelos BB

>`rosrun AstrodroidInitialNode --model R2` para el caso de los modelos R2 (alpha)

* _AstrodroidDomeControlNode_ - es el nodo que se encarga de poner en funcionamiento los componentes de la cúpula del modelo R2 o BB correspondiente. Este nodo se comunica con el nodo _AstrodroidBallControlNode_ para gestionar el estado del balanceado y la posición de la Cúpula en modelo BB. En caso de modelos R2 está pendiente la implementación.

* _AstrodroidBallControlNode_ - es el nodo que se encarga de control del balanceado de la esfera inferior en los Astromech de serie BB. Para ampliar las características de la bola, es el nodo con el que ha de comunicarse, este nodo se comunica directamente con el nodo _AstrodroidDomeControlNode_ para acciones, tales como, la coordinación del movimiento. 