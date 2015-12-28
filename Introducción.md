# Arquitectura Software

La arquitectura software de una Astromech se basa en la arquitectura software que tenemos en ROS, Robotic Operative System, está pensado para trabajar en 4 niveles conceptuales:

* Sistema de archivos
* Grafo de dependencias
* Comunidad
* Agentes Inteligentes

## Sistema de Archivos

El sistema de archivos se basa en el conceptos de pila, Stack en inglés, navegamos por pilas que son un conjunto de ficheros y directorios.

Éstos directorios contienen paquetes, en inglés Package, que son el elemento fundamental de ROS, de hecho el software para el Astromech está dentro de un paquete.

La forma de crear más software para tu Astromech es crear un nuevo paquete que se incorpora a la pila de Software, el paquete fundamental es Astrodroid que contiene los paquetes fundamentales para manejar el Astrodroid.

## Grafo de Dependencias

Permite de un vistazo ver las comunicaciones entre los Nodos que tenemos dentro del paquete Astrodroid.

## La Comunidad

La comunidad se compone de los miembros del grupo de Facebook, aquellas personas que colaboran aportando código fuente a la paquete Astrodroid y aquellos miembros que activamente colaboran en la difusión de las las actividades de R2 Builders Spanish Club.

## Agentes Inteligentes

Alojados en nuestra web, permite la intercambio de conocimiento entre los distintos Astromech registrados en la web.