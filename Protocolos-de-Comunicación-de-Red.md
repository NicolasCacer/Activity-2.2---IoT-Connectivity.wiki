En el ecosistema del Internet de las Cosas, los dispositivos deben ser capaces de comunicarse de manera eficiente, segura y con capacidad escalable. Para ello, se debe usar diferentes protocolos de red y de aplicación, los cuales definen cómo se transmiten, reciben y procesan los datos. Estos protocolos son esenciales porque cada escenario de IoT presenta restricciones particulares de energía, ancho de banda y latencia, por lo que es importante elegir adecuadamente el procolo para conseguir un sistema eficiente. Así, protocolos como MQTT, CoAP, HTTP, AMQP, ZigBee o LoRaWAN son escenciales para permitir integrar sensores, actuadores, gateways y aplicaciones en una red IoT.

## Protocolos relevantes para IoT

Se suele realizar una clasificación de las tecnologías de comunicación para IoT en función de su alcance, consumo energético y tasa de datos. Esta clasificación es útil porque no todas las aplicaciones de IoT requieren la misma infraestructura: algunas priorizan la cobertura geográfica y bajo consumo, mientras que otras demandan alta velocidad y baja latencia.

* LPWAN (Low-Power Wide Area Network): Son redes de largo alcance que sacrifican velocidad de transmisión para optimizar el consumo energético. _Ej: LoRaWAN_. [1]
* WPAN (Wireless Personal Area Network): Estas redes cubren distancias cortas, pero ofrecen la posibilidad de organizarse en topologías en malla, lo cual mejora la resiliencia de la red y permite que los dispositivos se comuniquen de manera indirecta a través de nodos intermedios. _Ej: ZigBee_. [1]
* Wi-Fi, Bluetooth y redes celulares: Son tecnologías más tradicionales que ofrecen mayor velocidad de transmisión y menores latencias, pero con un costo energético significativamente más alto. [1]

## Protocolos de aplicación
### MQTT (Message Queuing Telemetry Transport)

Es uno de los protocolos más utilizados en IoT debido a su modelo de comunicación publish/subscribe, el cual se basa en un broker central que gestiona el envío de mensajes desde los publicadores hacia los suscriptores. Está diseñado para trabajar en entornos de bajo ancho de banda, limitaciones de batería y CPU. [1]

Entre sus características clave se encuentran los niveles de Calidad de Servicio (QoS 0, 1 y 2), que permiten elegir la fiabilidad de la entrega de los mensajes; el uso de mensajes retenidos para mantener el último estado conocido; la configuración de un mensaje “will” que avisa cuando un cliente se desconecta inesperadamente; y las sesiones limpias o persistentes para mejorar la gestión de las conexiones. Su principal ventaja es ser ligero y eficiente, lo que lo convierte en una excelente opción para aplicaciones de telemetría y monitoreo remoto. [2]



