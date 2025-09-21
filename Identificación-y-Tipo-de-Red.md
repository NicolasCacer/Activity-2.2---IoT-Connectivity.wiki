# Identificación del Proceso

La solución IoT propuesta se beneficia de la conectividad al permitir que las personas cercanas a la zona de supervisión puedan acceder a la información del terreno en tiempo real a través de la red inalámbrica de la Alcaldía. Esta conectividad también posibilita el almacenamiento de datos para mantener registros históricos, lo cual es útil en procesos de pronóstico y análisis de tendencias. De esta manera, las autoridades pueden reaccionar con mayor rapidez y tomar decisiones informadas al contar con un tablero de control accesible dentro de la WLAN y desde Internet.

Sin embargo, es importante reconocer las limitaciones de este esquema: el acceso a la información está restringido únicamente a dispositivos que posean las credenciales de acceso. Esto significa que no es posible consultar los datos de manera anónima. De esta forma, la solución cumple con el objetivo de brindar un monitoreo confiable y seguro en el área supervisada, asegurando que la información solo sea accesible para las autoridades autorizadas en el lugar.

# Tipo de Red

La topología más adecuada para esta solución es la de estrella, ya que todos los sensores y actuadores se conectan directamente al punto de acceso central hacia el router que actúa como nodo principal de la red.  

Este esquema presenta varias ventajas:  
- Simplicidad de implementación: cada nodo solo necesita conectarse al Access Point  
- Facilidad de gestión: el control de seguridad y acceso se realiza desde un único dispositivo  
- Compatibilidad con el escenario planteado: la cobertura Wi-Fi de la Alcaldía asegura que todos los dispositivos estén dentro del alcance del router, evitando la necesidad de topologías más complejas como malla, bus, árbol o anillo  

La principal limitación de esta topología es que el gateway representa un punto único de falla crítico, pues si falla se pierde la comunicación. No obstante, sigue siendo la opción más adecuada, dado que corresponde a la infraestructura real de una WLAN dispuesta por la Alcaldía y se apoya en los protocolos de comunicación.

<p align="center">
<br/>
  <img width="861" height="485" alt="image" src="https://github.com/user-attachments/assets/5f107f47-ac09-44c6-a47a-0f7d07b2de9b" />
</p>

<p align="center">
  Imagen tomada de <a href="https://stl.tech/blog/network-topology-a-central-pillar-for-networks-operations">STL Tech Network Topology</a>
</p>

# Plataforma IoT

En esta actividad, la plataforma IoT se implementa mediante el software MQTT nativo de Cisco, el cual cumple con las siguientes funciones:  
- Actuar como broker/cliente MQTT, gestionando la comunicación bajo el modelo publish/subscribe  
- Administrar los dispositivos IoT conectados a la red  
- Ofrecer un dashboard accesible desde una red remota  

Entre los beneficios del uso de una plataforma IoT se encuentran:  
- Centralización de la comunicación, evitando que cada sensor tenga que intercambiar datos directamente con todos los demás dispositivos  
- Escalabilidad, ya que se pueden añadir más sensores sin modificar la lógica de los existentes  
- Simplificación en la gestión de protocolos y en la administración de la red IoT  
- Facilita la validación de la solución planteada al hacerla interactiva y visual  

La principal limitación es que la plataforma está restringida por Cisco Packet Tracer, dado que MQTT funciona desde la aplicación nativa, lo que dificulta el acceso al broker desde un navegador. Sin embargo, con el uso de la aplicación MQTT resulta suficiente para validar y demostrar el funcionamiento de la solución IoT propuesta.

# Diseño de la Red Simulada

El alcance de la solución en el simulador debe ser global, es decir, se debe poder acceder a la plataforma IoT desde cualquier parte del mundo. Para esto se debe segmentar el diseño en tres secciones: la red WLAN de la Alcaldía, la red de Internet y otra red local remota. Para esta simulación se tomó como red lejana una oficina de la Gobernación como ejemplo. De esta manera, el diseño de la red completa consiste en las partes previamente mencionadas, que se pueden observar en la siguiente imagen:

<img alt="image" src="https://github.com/user-attachments/assets/d1934f97-3d7c-4d84-9e38-9373ba81394a" />

## WLAN Alcaldía

Esta red conecta los dispositivos IoT que se encargan de recolectar la información necesaria. En este caso, por limitaciones dentro de Cisco Packet Tracer, se midieron solo las variables ambientales de lluvia y nivel de agua, representando los sensores de precipitación y humedad del suelo. Dado que los dispositivos IoT tipo SBC (Single-Board Computer) no soportan entradas analógicas, fue necesario tomar las medidas a partir del código embebido dentro de cada microprocesador. Para las variables de inclinación y vibración se utilizaron valores aleatorios generados dentro de rangos especificados (0 a 5 grados de inclinación y 0 a 2 g de aceleración).  

Lo que sí se pudo mostrar con actuadores fueron las señales in situ de tipo lumínica, sonora y visual mediante una pantalla. Para este diseño, se conectaron dos dispositivos IoT idénticos a un punto de acceso inalámbrico, el cual está enlazado al router que provee la conexión de la red local con Internet. Así mismo, se conectó otro SBC que ejecuta el MQTT Broker, aunque este rol también puede ser gestionado desde otros dispositivos como computadores dentro o fuera de la WLAN de la Alcaldía. Se decidió dejar el broker dentro de la LAN para garantizar que no se pierda la comunicación si falla la conexión a Internet. De la misma manera, dentro de la red local se conectaron dos dispositivos (teléfono celular y laptop) por vía inalámbrica. Con esto se puede probar la comunicación local dentro de la WLAN de la Alcaldía.

## Internet

Como la WLAN requiere acceso a Internet, el router se encarga de proveer la interfaz pública que le permite enviar y recibir información de redes remotas. En este ejemplo, el router se conecta a un elemento tipo Cloud (Internet o proveedor de servicios de Internet en Cisco), el cual permite la conexión con redes externas. La segunda red, que corresponde a la oficina remota, a su vez también se encuentra conectada al "Internet", lo cual significa que existen los medios para comunicarse desde la oficina remota con el broker de la WLAN de la Alcaldía.

## Oficina remota

En este escenario se simuló una red tipo SOHO (Small Office Home Office) en la cual hay dispositivos como un computador de escritorio conectado por Ethernet, y una laptop y un smartphone conectados de manera inalámbrica. Tanto para la WLAN como para la red SOHO se utilizaron dispositivos tipo Access Point para brindar Wi-Fi, debido a que con otros dispositivos (Home Gateways o Wireless Routers) no fue posible establecer una comunicación adecuada con el protocolo MQTT. Por esta razón, el único dispositivo que permitió una transmisión efectiva y rápida en la simulación fue el Access Point.
