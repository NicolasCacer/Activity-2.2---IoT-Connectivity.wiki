En el ecosistema del Internet de las Cosas, los dispositivos deben ser capaces de comunicarse de manera eficiente, segura y con capacidad escalable. Para ello, se debe usar diferentes protocolos de red y de aplicación, los cuales definen cómo se transmiten, reciben y procesan los datos. Estos protocolos son esenciales porque cada escenario de IoT presenta restricciones particulares de energía, ancho de banda y latencia, por lo que es importante elegir adecuadamente el procolo para conseguir un sistema eficiente. Así, protocolos como MQTT, CoAP, HTTP, AMQP, ZigBee o LoRaWAN son escenciales para permitir integrar sensores, actuadores, gateways y aplicaciones en una red IoT.

# Protocolos relevantes para IoT

Se suele realizar una clasificación de las tecnologías de comunicación para IoT en función de su alcance, consumo energético y tasa de datos. Esta clasificación es útil porque no todas las aplicaciones de IoT requieren la misma infraestructura: algunas priorizan la cobertura geográfica y bajo consumo, mientras que otras demandan alta velocidad y baja latencia.

* LPWAN (Low-Power Wide Area Network): Son redes de largo alcance que sacrifican velocidad de transmisión para optimizar el consumo energético. _Ej: LoRaWAN_. [1]
* WPAN (Wireless Personal Area Network): Estas redes cubren distancias cortas, pero ofrecen la posibilidad de organizarse en topologías en malla, lo cual mejora la resiliencia de la red y permite que los dispositivos se comuniquen de manera indirecta a través de nodos intermedios. _Ej: ZigBee_. [1]
* Wi-Fi, Bluetooth y redes celulares: Son tecnologías más tradicionales que ofrecen mayor velocidad de transmisión y menores latencias, pero con un costo energético significativamente más alto. [1]

## Protocolos de aplicación
**MQTT (Message Queuing Telemetry Transport)**

Es uno de los protocolos más utilizados en IoT debido a su modelo de comunicación publish/subscribe, el cual se basa en un broker central que gestiona el envío de mensajes desde los publicadores hacia los suscriptores. Está diseñado para trabajar en entornos de bajo ancho de banda, limitaciones de batería y CPU. [1]

Entre sus características clave se encuentran los niveles de Calidad de Servicio (QoS 0, 1 y 2), que permiten elegir la fiabilidad de la entrega de los mensajes; el uso de mensajes retenidos para mantener el último estado conocido; la configuración de un mensaje “will” que avisa cuando un cliente se desconecta inesperadamente; y las sesiones limpias o persistentes para mejorar la gestión de las conexiones. Su principal ventaja es ser ligero y eficiente, lo que lo convierte en una excelente opción para aplicaciones de telemetría y monitoreo remoto. [2]

**REST/HTTP**

Es el estándar de uso de la web, lo cual facilita la integración con APIs y servicios web. Su carácter stateless lo hace robusto para aplicaciones distribuidas, pero su sobrecarga y consumo de ancho de banda puede ser un inconveniente en dispositivos con recursos limitados. [1]

**CoAP (Constrained Application Protocol)**

Es un protocolo inspirado en el modelo REST de HTTP, pero diseñado específicamente para dispositivos y redes con restricciones. Funciona sobre UDP, lo que lo hace más eficiente en términos de sobrecarga y consumo de recursos. Es muy adecuado para redes de sensores con recursos limitados que necesiten interoperar con la web, aunque no es tan usado en aplicaciones masivas como MQTT. [1]

## Transporte y Seguridad

Un aspecto crítico en IoT es garantizar que los protocolos de aplicación se transporten de forma segura y eficiente sobre la red.

**MQTT**

Funciona sobre TCP/IP, lo que asegura la confiabilidad de la transmisión, y puede utilizar WebSockets para integrarse con aplicaciones web. La seguridad se logra mediante TLS, pero esto introduce un costo adicional en rendimiento. _“Mostly brokers provide security based on TLS, but TLS affects the performance significantly, especially CPU usage during the handshake”_ [2]. Esto implica que en dispositivos de muy baja potencia puede ser necesario usar gateways intermedios.

**CoAP**
Al basarse en UDP, requiere de DTLS (Datagram TLS) para ofrecer confidencialidad, autenticación e integridad de los mensajes. Esto permite que CoAP sea comparable en seguridad con HTTPs, aunque sigue siendo un desafío optimizar el rendimiento en dispositivos con recursos limitados. [1]

# Incorporación de MQTT 

El protocolo MQTT se ha consolidado como uno de los estándares más utilizados en el Internet de las Cosas por su eficiencia y flexibilidad. Diseñado desde sus inicios para funcionar en dispositivos con recursos limitados, Soni y Makwana (2017) destacan que _“MQTT … was intended to work on low-power machines as a light-weight protocol”_ [1]. Esta característica lo convierte en una opción ideal para entornos optimizizados, como en redes IoT y aplicaciones de monitoreo remoto.

Una de sus principales ventajas es el modelo de comunicación publish/subscribe, en el que los dispositivos emisores publican información en un broker central, y los receptores simplemente se suscriben a los temas de interés. Esto facilita la escalabilidad y la integración de múltiples aplicaciones en la misma red sin generar sobrecarga en los dispositivos finales.

Finalmente, es importante mencionar que MQTT también se adapta fácilmente a escenarios donde se requiere reforzar la confidencialidad y la integridad de los datos. En este sentido, Aguirre, Aranda y Balich (2019) destacan que _“cifrar el mensaje de MQTT, garantiza que los mensajes enviados no podrán ser manipulado o leído sin tener la clave para descifrarlo”_ [3]. Esto demuestra que, además de su eficiencia en la comunicación, el protocolo puede integrarse con mecanismos modernos de cifrado y autenticación, asegurando un nivel de protección adecuado para las aplicaciones IoT.

Por estas razones, MQTT resulta ser la opción más adecuada para el diseño de nuestra actividad de IoT.





