# Proyecto Integrador Diplomatura IOT - Grupo 4
  
## Sistema de monitoreo de temperatura de Shelters Industriales usando nodos IOT ESP32 con comunicacion MQTT y gestion de datos por Node-RED, MySQL y Grafana

> **Palabras claves:** IOT, ESP32, LM35, MQTT, Node-RED, MySQL, Grafana  

|Integrantes|Contacto|
|---|---|
|inte|[inte@mail.com](inte@mail.com)|
|inte|[inte@mail.com](inte@mail.com)|
|inte|[inte@mail.com](inte@mail.com)|
|inte|[inte@mail.com](inte@mail.com)|
 

## 1. Introduccion
#### Fundamentacion y contexto
Un shelter es un refugio/habitacion de resguardo de equipos industriales que deben operar en locaciones remotas donde los sistemas de monitoreo de temperatura son criticos para garantizar la correcta operacion de los equipos.

#### Descripcion General
El sistema de monitoreo realiza adquisiciones periodicas de temperatura desde un *nodo sensor IOT* ubicado en el shelter que transmite los datos por [MQTT](https://mqtt.org/) 
a un servidor remoto encargado de registrarlos en una base de datos [MySQL](https://www.mysql.com/) y de proveer una adecuada presentacion a traves de los [dashboards](https://es.wikipedia.org/wiki/Dashboard_(software)) de [Grafana](https://grafana.com/)  

<img src="https://github.com/belferramola/DiploTest/blob/main/wiki_images/esquema_general.png" alt="Esquema general" width="60%" height="60%">  

## 2. Implementacion
#### Sensor de temperatura

La adquisicion de temperatura la realiza el sensor analogico [LM35](https://www.ti.com/lit/ds/symlink/lm35.pdf) que genera un nivel de tension proporcional a la temperatura ambiente con una factor de escala de 10mV/ºC. Este valor de tension es luego digitalizado por el ADC[^1] del nodo [ESP32](https://www.espressif.com/en/products/devkits).   

[^1]: Conversor Analogico/Digital.

<img src="https://github.com/belferramola/DiploTest/blob/main/wiki_images/lm35_curva.bmp" alt="Curva Transferencia Temp/Tension" width="60%" height="60%">  

