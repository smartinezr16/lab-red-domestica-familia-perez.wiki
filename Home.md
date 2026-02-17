# Red Doméstica de Streaming - Familia Pérez 
### Presentado por: Daniel David Gutierrez, Manuel Cardozo, Santiago Martinez

## 1. Introducción
Hoy en día, el acceso a servicios digitales como plataformas de streaming depende del correcto funcionamiento de las redes de comunicación y de una infraestructura bien diseñada. Los usuarios esperan experiencias rapidas y sin interrupciones, donde las aplicaciones respondan de manera casi inmediata y gestionen los datos de forma eficiente, ya que esto influye directamente en el rendimiento del servicio y en la satisfacción del cliente [1]. Para garantizar una conexión eficiente entre un usuario y un servidor remoto, es necesario comprender tanto la estructura física de la red como los protocolos que permiten la transmisión de datos.

En este reto, el equipo asume el rol de consultores de redes y comunicación de datos con el objetivo de diseñar una topología que conecte el hogar de la familia Pérez con el servicio remoto de la plataforma Disney+. Para ello, se construirá una topología de red funcional en Cisco Packet Tracer que incluya la red LAN/WLAN del hogar, la simulación de internet mediante el Cloud-PT y el centro de datos correspondiente. Finalmente, se evaluará el flujo de datos al rededor de la topología de red utilizando herramientas como el comando ping y el navegador web (web browser), verificando que la comunicación cumpla con los protocolos establecidos en el modelO TCP/IP.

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
La topología implementada en la solución corresponde a una topología en estrella. En este tipo de red, todos los dispositivos se conectan directamente a un punto central en el caso de este experimento al Switch 1, que se encarga de gestionar la comunicación entre ellos. A diferencia de otras topologías como la de Bus que comparten el mismo canal, en la topología en estrella cada conexión es independiente, lo que facilita la organización, el control y la detección de fallos en la red [3].

En el diseño propuesto, el Switch 1 cumple la función de dispositivo central, ya que a él se conectan directamente los computadores (PC1 Y PC2), el Router inalámbrico (WRT300N) y el segundo switch (Switch2). Este segundo switch permite extender la red hacia el servidor, manteniendo una estructura centralizada. Esta configuración hace que la red sea más fácil de administrar, permite identificar problemas más rapido y mejora la comunicación entre los dispositivos.
<img width="863" height="526" alt="topologia" src="https://github.com/user-attachments/assets/aab75677-caef-4e1a-82eb-4b951f544c4b" />

## 5. Arquitectura y Servicios
La arquitectura implementada corresponde al modelo Cliente–Servidor.

Este modelo es el mismo que se utiliza en Internet, donde múltiples usuarios (clientes) se conectan a servidores para solicitar y recibir información. En este caso, los computadores (PC1 Y PC2) y dispositivos móviles (Smartphone1 y Smartphone2) actúan como clientes que envían solicitudes que pasan por el Switch1 y Switch2 llegando al servidor web configurado en la red.

Este modelo permite que varios clientes accedan simultáneamente a los servicios proporcionados por un servidor, lo cual es fundamental para aplicaciones modernas como plataformas de streaming [4]. En el caso del reto proporcionar acceso a Disney+ para la familia Perez.

Servicios configurados:

- DHCP: Activado en el router inalámbrico para asignar direcciones IP automáticamente a los dispositivos de la red.
- HTTP: Activado en el servidor para permitir el acceso mediante navegador web.
- Configuración IP (DHCP): En la red se utilizó DHCP en el router inalámbrico para asignar automáticamente direcciones IP a los dispositivos finales (PCs y smartphones), lo que simula el funcionamiento real de una red doméstica. 
- Configuración IP (Static): El servidor fue configurado con una dirección IP estática para garantizar que mantuviera una dirección fija y accesible, permitiendo que los clientes pudieran conectarse siempre al mismo servicio web sin cambios en la dirección.
<img width="873" height="267" alt="Static IP Server" src="https://github.com/user-attachments/assets/c788ef97-f03e-44e0-9a41-d7605857f676" />

## 6. Protocolos y Modelos
En la implementación de la red se utilizaron principalmente los siguientes protocolos de seguridad y modelos de comunicación:

- Modelo TCP/IP:En el desarrollo del laboratorio se trabajó principalmente bajo el modelo TCP/IP, ya que los protocolos implementados (HTTP, ICMP, TCP, IP y DHCP) pertenecen a este modelo y operan en sus diferentes capas.

Para comprender con mayor claridad en qué capa funcionaba cada protocolo, se consultó como apoyo teórico a la Inteligencia Artificial (ChatGPT). A partir de esta consulta se entendió que:

- HTTP opera en la capa de Aplicación y permite que los clientes soliciten y reciban la página web del servidor.

- TCP opera en la capa de Transporte y garantiza que los datos lleguen completos y en orden.

- IP e ICMP operan en la capa de Internet, donde IP se encarga del direccionamiento y ICMP permite verificar la conectividad mediante el comando ping.

- DHCP opera en la capa de Aplicación y permite la asignación automática de direcciones IP a los dispositivos cliente. 

<img width="926" height="671" alt="image" src="https://github.com/user-attachments/assets/e341c499-eee5-4f70-93af-772e2d529d7e" />

- ICMP: En este proyecto se empleó ICMP a través del comando ping para verificar la conectividad entre los dispositivos de la red doméstica y el servidor. El comando ping envía mensajes ICMP Echo Request al servidor y espera una respuesta ICMP Echo Reply. La recepción exitosa de estas respuestas confirmó que el servidor era alcanzable y que la comunicación en la red estaba funcionando correctamente [5]. Para validar la conectividad de la red, se realizó una prueba desde el dispositivo PC1 utilizando el comando "ping 192.168.0.50"
<img width="878" height="318" alt="ICMP" src="https://github.com/user-attachments/assets/ed52fec4-f017-45b9-9643-b7752200df23" />

- HTTP: Se utilizó el protocolo HTTP para acceder al servicio web configurado en el servidor. Este protocolo permitió que los clientes (PC1, PC2, Smartphone1 y Smartphone2) enviaran solicitudes y recibieran la página web simulada. Primero verificamos que el servicio de HTTP este encendido (ON) en el Servidor (Server 0):
<img width="881" height="395" alt="HTTP on" src="https://github.com/user-attachments/assets/d57d2f17-6523-4797-899c-cc27eb39f2cf" />
- Luego validamos con la url "http://192.168.0.50" en el dispositivo PC 2:
<img width="880" height="712" alt="validacion http" src="https://github.com/user-attachments/assets/d55ff35c-6fdc-4217-b041-a75c693552cd" />

## 7. Validación de la Solución

### Configuración SSID
Para comprender el concepto de SSID y su función dentro de una red inalámbrica, se utilizó la herramienta de Inteligencia Artificial (ChatGPT) como apoyo teórico. A través de esta consulta se aclaró que el SSID corresponde al nombre visible de la red WiFi y que debe configurarse desde la sección "Wireless – Basic Wireless Settings" del router.
Con la información comprendida sobre el SSID, se configuró la red inalámbrica con el nombre "Casa_Perez" en modo abierto (sin autenticación) para simplificar el funcionamiento en la practica del laboratorio, permitiendo que los dispositivos móviles la localizaran, se conectaran automáticamente y recibieran dirección IP mediante DHCP, confirmando así el correcto funcionamiento de la red WLAN.

- Router:
<img width="885" height="719" alt="image" src="https://github.com/user-attachments/assets/895feb2d-423a-4893-bd59-c024c88df7b0" />
- Dispositivos conectados mediante WiFi:
<img width="879" height="404" alt="image" src="https://github.com/user-attachments/assets/db6c8c18-625a-46b6-9096-e8bacdd67cf3" />
<img width="878" height="407" alt="image" src="https://github.com/user-attachments/assets/20ce3aee-4a51-4286-8dfe-04bb455c1d5b" />

### Pruebas de Conectividad con Ping
Para comprobar el correcto funcionamiento de la red implementada, se realizaron pruebas de conectividad y acceso al servicio web desde los dispositivos de la red doméstica (PC1, PC2, Smarthphone1 y Smartphone2).

- Desde cada dispositivo se ejecutó el siguiente comando "ping 192.168.0.50" en la consolade cada uno, donde 192.168.0.50 corresponde a la dirección IP estatica configurada en el servidor.

<img width="873" height="360" alt="Ping pc1" src="https://github.com/user-attachments/assets/e74719eb-1f57-48e4-96ab-fed82403088d" />

<img width="884" height="358" alt="Ping pc2" src="https://github.com/user-attachments/assets/175606c5-3010-4812-bccf-70b95d5b7fab" />

<img width="883" height="358" alt="Smartphone 1" src="https://github.com/user-attachments/assets/41fdb85f-c578-4426-8c9b-32145d4a9951" />

<img width="884" height="359" alt="Smartphone 2" src="https://github.com/user-attachments/assets/647029f3-2dce-4be7-aa26-9988c475e51e" />

El resultado obtenido fue:

- 4 paquetes enviados  
- 4 paquetes recibidos  
- 0% de pérdida  

Esto confirma que:

- La configuración IP es correcta.  
- El servidor es alcanzable dentro de la red.  
- Los switches (Switch1 y Switch2) están funcionando correctamente.  
- El protocolo ICMP opera adecuadamente.

### Acceso desde el Navegador
Para comprobar el acceso al servicio Disney+, desde el navegador (Web Browser) de cada dispositivo de la red domestica se ingreso la sigiente dirección "http://192.168.0.50".

<img width="883" height="311" alt="Web pc1" src="https://github.com/user-attachments/assets/1ad95579-fe0f-4f59-9fe0-32a49d204a7e" />

<img width="882" height="294" alt="Web pc2" src="https://github.com/user-attachments/assets/45a25dab-81f7-445e-92d5-5bac874732bf" />

<img width="878" height="291" alt="Web sm1" src="https://github.com/user-attachments/assets/28de95d5-417f-43af-a88f-f66dc1380bc8" />

<img width="885" height="289" alt="Web 2" src="https://github.com/user-attachments/assets/6f068fd4-6471-4655-b3c7-48e74bf79cba" />

La página web cargó correctamente, lo que demuestra que:

- El servicio HTTP está activo en el servidor.  
- Existe comunicación cliente-servidor.  
- La red permite que los dispositivos accedan correctamente al servicio web en este caso Disney+.

## 8. Desafíos Encontrados

Durante el desarrollo del prototipo en Cisco Packet Tracer se presentaron algunos desafíos, que permitieron al equipo investigar y comprender el funcionamiento e intercambio de datos de una topologia para proporcionar un servicio web.

### Desafío 1: Configuración del direccionamiento IP
Inicialmente no se tenía conocimiento claro sobre el uso de direcciones IP dinámicas (DHCP) y direcciones IP estáticas (Static), por lo que surgieron dudas sobre cómo configurarlas correctamente dentro de la red.

Fue necesario comprender cómo funciona el rango DHCP del router, cómo identificarlo en la configuración (DHCP Server Settings) y cómo seleccionar una dirección IP fija para el servidor sin generar conflictos.

Para aclarar estos conceptos, se hizo uso de Inteligencia Artificial (ChatGPT). A través de esta herramienta se explicó la diferencia entre direccionamiento dinámico y estático, así como la importancia de elegir una IP fuera del rango asignado automáticamente por el DHCP.

Posteriormente, se ingresó al router inalambrico donde se configuro como “Starting IP Address” la dirección 192.168.0.100 y permite un máximo de 50 usuarios, lo que significa que el DHCP asigna automáticamente direcciones desde 192.168.0.100 hasta 192.168.0.149. Por esta razón, se eligió la dirección 192.168.0.50 para el servidor, ya que se encuentra dentro de la red (192.168.0.0 con máscara 255.255.255.0) y fuera del rango asignado automáticamente por el DHCP, evitando conflictos con otros dispositivos.
<img width="880" height="280" alt="image" src="https://github.com/user-attachments/assets/72026203-4807-49f8-a34f-3554c19cb91c" />

<img width="878" height="713" alt="image" src="https://github.com/user-attachments/assets/a361f7c6-2cfb-4a0b-9da0-676a12fc6e48" />

### Desafío 2: Activación del servicio HTTP en el servidor
Luego de de asignar una direccion IP valida para el servidor y que respondiera al comando "ping", la página web no cargaba en el navegador. Se consulto a la Inteligencia Artificial (ChatGPT) por que ocurria esto y se nos ayudo a identificar que el servicio HTTP del servidor estaba desactivado (OFF). Fue necesario ingresar a la configuración del servidor y activar manualmente el servicio HTTP para permitir que los clientes (PC1, PC2, Smartphone1 y Smartphone 2) accedieran correctamente a la página web simulada.

- Servicio HTTP Off:
<img width="879" height="717" alt="Captura de pantalla 2026-02-17 101345" src="https://github.com/user-attachments/assets/5f6d93f9-b017-482c-9cfd-434d8c2f2049" />
- Resultado en la web:
<img width="875" height="715" alt="Captura de pantalla 2026-02-17 101427" src="https://github.com/user-attachments/assets/7a9eaaba-6401-4dfd-b4bd-95e546205951" />

- Servicio HTTP On:
<img width="879" height="713" alt="image" src="https://github.com/user-attachments/assets/e6b491d8-a28b-446b-84d1-614b94556c61" />
- Resultado en la web:
<img width="881" height="323" alt="image" src="https://github.com/user-attachments/assets/ad8a68e4-b188-4dd9-bbee-468d67e5bdb9" />

Luego de seguir los pasos proporcionados por la IA pudimos ver la Web funcionando correctamente.

## 9. Conclusiones
A partir del desarrollo de este laboratorio se logró diseñar e implementar una red doméstica funcional en Cisco Packet Tracer, integrando dispositivos cableados e inalámbricos dentro de una misma LAN.

Uno de los principales aprendizajes fue comprender la diferencia entre direcciones IP dinámicas (DHCP) y direcciones IP estáticas. Se entendió que los dispositivos cliente (PC1, PC2, Smartphone1 y Smartphone2) pueden utilizar DHCP para recibir automáticamente su configuración de red, lo que facilita la administración. Sin embargo, el servidor debe tener una dirección IP estática, ya que los clientes necesitan una dirección fija para poder localizarlo en nuestro caso se uso la IP "192.168.0.50". Si el servidor utilizara DHCP, su dirección podría cambiar y el servicio web dejaría de funcionar correctamente.

Se validó la conectividad mediante el uso del protocolo ICMP a través del comando ping, comprobando la comunicación entre los dispositivos y el servidor. En seguida, se verificó el funcionamiento del servicio web mediante el protocolo HTTP, confirmando que la red permitía el acceso correcto a nivel de aplicación. Durante este proceso se comprendió que no es suficiente con que el servidor responda al ping (ICMP), ya que esto solo confirma conectividad básica. Para que la página web funcione correctamente, es necesario que el servicio HTTP esté activado directamente desde el servidor. Una vez encendido dicho servicio, los dispositivos pudieron acceder exitosamente a la página web.

Adicionalmente, se configuró una red inalámbrica "Casa_Perez" con SSID definido desde el router, comprobando que los dispositivos móviles podían conectarse y recibir configuración automática de red.

Finalmente, la práctica permitió reforzar la comprensión de los modelos OSI y TCP/IP, la interacción entre dispositivos dentro de una LAN/WLAN y el funcionamiento de los protocolos que hacen posible la comunicación entre clientes y servidores. Esto evidencia cómo una correcta configuración de red es fundamental para garantizar red estable, acceso continuo a los servicios y una experiencia satisfactoria para el usuario.

## 10. Uso de Inteligencia Artificial
Durante el desarrollo del laboratorio se utilizó la herramienta de Inteligencia Artificial ChatGPT (OpenAI) como apoyo teórico para aclarar conceptos técnicos relacionados con redes y configuración en Cisco Packet Tracer.

### Consultas Realizadas
El equipo consulto a la IA principalmente para:

- Comprender la diferencia entre direcciones IP dinámicas (DHCP) y direcciones IP estáticas.

- Entender cómo funciona el rango DHCP del router inalámbrico.

- Determinar cómo asignar una IP estática al servidor sin generar conflictos.

- Identificar por qué la página web no cargaba a pesar de que el servidor respondía al ping (se detectó que el servicio HTTP estaba desactivado).

- Aclarar la relación entre los protocolos ICMP, HTTP y el modelo TCP/IP.

- ¿Qué es TCP y como funciona en el modelo TCP/IP?

- En una red doméstica configurada en Cisco Packet Tracer, ¿qué función cumple cada protocolo (HTTP, ICMP, TCP, IP y DHCP) dentro del modelo TCP/IP?

### Validación de la Información
Cada explicación fue validada mediante pruebas prácticas en Cisco Packet Tracer:

- Se revisó directamente el rango DHCP en el router inalámbrico.

- Se comprobó que la IP 192.168.0.50 estuviera dentro de la red y fuera del rango dinámico.

- Se verificó que el servicio HTTP debía activarse manualmente para que la página web funcionara.

- Se realizaron pruebas con el comando ping para confirmar conectividad real.

Esto permitió al equipo confirmar que las explicaciones teóricas coincidían con el comportamiento práctico de la topología de red implementada.

## 11. Referencias (Formato IEEE)
[1] Red Hat, “¿Qué es el streaming de datos?,” Red Hat, s. f. [En línea]. Disponible en: https://www.redhat.com/es/topics/integration/what-is-streaming-data.

[2] Mozilla Developer Network (MDN), “Descripción general de HTTP,” MDN Web Docs. [En línea]. Disponible en: https://developer.mozilla.org/es/docs/Web/HTTP/Guides/Overview.

[3] CloudMyLab, “Star Network Topology,” CloudMyLab Blog. [En línea]. Disponible en: https://blog.cloudmylab.com/star-network-topology.

[4] InfraNetworking, “Modelo cliente-servidor,” InfraNetworking Blog. [En línea]. Disponible en: https://blog.infranetworking.com/modelo-cliente-servidor/#Importancia_del_modelo_cliente_servidor.

[5] Dotcom-Monitor, “¿Qué es un ping (ICMP)?,” Dotcom-Monitor. [En línea]. Disponible en: https://www.dotcom-monitor.com/es/aprende-con-dotcom-monitor/glosario/que-es-un-ping-icmp/.
