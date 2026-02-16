# Red Doméstica de Streaming - Familia Pérez

## 1. Introducción
Hoy en día, el acceso a servicios digitales como plataformas de streaming depende del correcto funcionamiento de las redes de comunicación y de una infraestructura bien diseñada. Los usuarios esperan experiencias rapidas y sin interrupciones, donde las aplicaciones respondan de manera casi inmediata y gestionen los datos de forma eficiente, ya que esto influye directamente en el rendimiento del servicio y en la satisfacción del cliente [1]. Para garantizar una conexión eficiente entre un usuario y un servidor remoto, es necesario comprender tanto la estructura física de la red como los protocolos que permiten la transmisión de datos.

En este reto, el equipo asume el rol de consultores de redes y comunicación de datos con el objetivo de diseñar una topología que conecte el hogar de la familia Pérez con el servicio remoto de la plataforma Disney+. Para ello, se construirá una topología de red funcional en Cisco Packet Tracer que incluya la red LAN/WLAN del hogar, la simulación de internet mediante el Cloud-PT y el centro de datos correspondiente. Finalmente, se evaluará el flujo de datos al rededor de la topología de red utilizando herramientas como el comando ping y el navegador web (web browser), verificando que la comunicación cumpla con los protocolos establecidos en los modelos OSI y TCP/IP.

## 2. Elementos de Red Utilizados
Para la implementación de la red se utilizaron los siguientes dispositivos:

- PC (PC1 y PC1): Dispositivos finales utilizados para probar la conectividad y acceder al servicio web (Disney+).
- Smartphones: Dispositivos móviles conectados mediante red inalámbrica (WLAN).
- Switch 2960-24TT (Switch1 y Switch2): Dispositivos encargados de interconectar los equipos dentro de la red local.
- Router inalámbrico WRT300N: Permite la conexión WiFi, la asignación automática de direcciones IP (DHCP) y la salida hacia la red simulada.
- Server-PT: Servidor configurado con IP estática y servicio HTTP (protocolo de comunicación que permite cualquier intercambio de datos en la Web) [2]. Permite simular la plataforma de streaming.
- Cloud-PT: Representa la conexión a Internet dentro del entorno simulado.

## 3. Tipo de Redes Implementadas
Para la construccion de la red se implementaron los siguientes tipos de red:

- LAN: Red local cableada que comunica PC (1 y 2), switch (1 y 2) y el servidor.
- WLAN: Red inalámbrica creada por el router WRT300N para dispositivos móviles Smartphone (1 y 2).
- WAN (simulada): Representada por el Cloud-PT, que simula la conexión hacia Internet.

## 4. Topología de Red
La topología implementada en la solución corresponde a una topología en estrella. En este tipo de red, todos los dispositivos se conectan directamente a un punto central en el caso de este experimento al Switch 1, que se encarga de gestionar la comunicación entre ellos. A diferencia de otras topologías como la de Bus o Anillo donde los equipos comparten el mismo canal o dependen del paso de datos por cada nodo, en la topología en estrella cada conexión es independiente, lo que facilita la organización, el control y la detección de fallos en la red [3].

En el diseño propuesto, el Switch1 cumple la función de dispositivo central, ya que a él se conectan directamente los computadores, el router inalámbrico y el segundo switch. Este segundo switch permite extender la red hacia el servidor, conservando la estructura jerárquica y centralizada. Esta implementación facilita la administración, el mantenimiento y la detección de fallos, además de permitir una comunicación más eficiente entre los dispositivos conectados. 

## 5. Arquitectura y Servicios

## 6. Protocolos y Modelos

## 7. Validación de la Solución

## 8. Desafíos Encontrados

## 9. Conclusiones

## 10. Referencias (Formato IEEE)
[1] Red Hat, “¿Qué es el streaming de datos?,” Red Hat, s. f. [En línea]. Disponible en: https://www.redhat.com/es/topics/integration/what-is-streaming-data.

[2] Mozilla Developer Network (MDN), “Descripción general de HTTP,” MDN Web Docs. [En línea]. Disponible en: https://developer.mozilla.org/es/docs/Web/HTTP/Guides/Overview.

[3] CloudMyLab, “Star Network Topology,” CloudMyLab Blog. [En línea]. Disponible en: https://blog.cloudmylab.com/star-network-topology.
