# Proyecto Integrador Diplomatura IOT - Grupo 4
---
## Sistema de monitoreo de temperatura de Shelters Industriales usando nodos IOT ESP32 con comunicacion MQTT y gestion de datos por Node-RED, MySQL y Grafana

> **Palabras claves:** IOT, ESP32, LM35, MQTT, Node-RED, MySQL, Grafana

### Introduccion
#### 1. Fundamentacion y contexto
Un shelter es un refugio/habitacion de resguardo de equipos industriales que deben operar en locaciones remotas donde los sistemas de monitoreo de temperatura son criticos para garantizar la correcta operacion de los equipos.

#### 2. Descripcion General
El sistema de monitoreo realiza adquisiciones periodicas de temperatura desde un *nodo sensor IOT* ubicado en el shelter que transmite los datos por [MQTT](https://mqtt.org/) 
a un servidor remoto encargado de registrarlos en una base de datos [MySQL](https://www.mysql.com/) y de proveer una adecuada presentacion a traves de los [dashboards](https://es.wikipedia.org/wiki/Dashboard_(software)) de [Grafana](https://grafana.com/) 
[imagen](https://github.com/belferramola/DiploTest/blob/main/wiki_images/esquema_general.png)
#### 3. Implementacion
**El sensor** que fisicamente mide la temperatura es el sensor analogico [LM35](https://www.ti.com/lit/ds/symlink/lm35.pdf) que produce un nivel de tension proporcional a la temperatura.  
**La digitalizacion** de esta tension la realiza el nodo ESP32
