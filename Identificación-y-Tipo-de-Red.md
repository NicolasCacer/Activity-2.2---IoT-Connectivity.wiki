# Identificación del Proceso

La solución IoT propuesta se beneficia de la conectividad al permitir que las personas cercanas a la zona de supervisión puedan acceder a la información del terreno en tiempo real a través de la red inalámbrica de la Alcaldía. Esta conectividad también posibilita el almacenamiento de datos para mantener registros históricos, lo cual es útil en procesos de pronóstico y análisis de tendencias. De esta manera, las autoridades pueden reaccionar con mayor rapidez y tomar decisiones informadas al contar con un tablero de control accesible dentro de la WLAN.

Sin embargo, es importante reconocer las limitaciones de este esquema: al tratarse de una red local, el acceso a la información está restringido únicamente a dispositivos que se encuentren dentro de la cobertura de la Wi-Fi de la Alcaldía. Esto significa que no es posible consultar los datos de manera remota a través de internet. Aun así, la solución cumple con el objetivo de brindar un monitoreo confiable y seguro en el área supervisada, asegurando que la información solo sea accesible para las autoridades autorizadas en el lugar.

# Tipo de Red
La topología más adecuada para esta solución es la de estrella, ya que todos los sensores y actuadores se conectan directamente al punto de acceso central (gateway). El gateway concentra el tráfico hacia el IoT Server embedido y actúa como nodo principal de la red.  

Este esquema presenta varias ventajas:  
- Simplicidad de implementación: cada nodo solo necesita conectarse al gateway.  
- Facilidad de gestión: el control de seguridad y acceso se realiza desde un único punto.  
- Compatibilidad con el escenario planteado: la cobertura Wi-Fi de la Alcaldía asegura que todos los dispositivos estén dentro del alcance del router, evitando la necesidad de topologías más complejas como malla, bus, árbol o anillo.

La principal limitación de esta topología es que el gateway representa un punto único de falla. No obstante, sigue siendo la opción más adecuada, dado que corresponde a la infraestructura real de una WLAN puesta por la alcaldía.

<p align="center">
<br/>
  <img width="861" height="485" alt="image" src="https://github.com/user-attachments/assets/5f107f47-ac09-44c6-a47a-0f7d07b2de9b" />
</p>

<p align="center">
  Imagen tomada de <a href="https://stl.tech/blog/network-topology-a-central-pillar-for-networks-operations">STL Tech Network Topology</a>
</p>



# Plataforma IoT

En esta actividad, la platforma IoT se implementa mediante el servidor embedido, el cual cumple con las siguientes funciones:  
- Actuar como broker MQTT, gestionando la comunicación bajo el modelo publish/subscribe.  
- Administrar los dispositivos IoT conectados a la red.  
- Ofrecer un dashboard accesible desde un navegador en un PC o smartphone.  

Entre los beneficios del uso de una plataforma IoT se encuentran:  
- Centralización de la comunicación, evitando que cada sensor tenga que intercambiar datos directamente con todos los demás dispositivos.  
- Escalabilidad, ya que se pueden añadir más sensores sin modificar la lógica de los existentes.  
- Simplificación en la gestión de protocolos y en la administración de la red IoT.  
- Facilita la validación de la solución planteada al hacerla interactiva y visual.  

La principal limitación es que la plataforma funciona únicamente dentro del entorno local, sin posibilidad de integrarse a servicios en la nube. Sin embargo, resulta suficiente para validar y demostrar el funcionamiento de la solución IoT propuesta.

# Diseño de la Red Simulada
Considerando las limitaciones al implementar la simulación en Cisco Packet Tracer, se realizó el diseño de una red local WLAN que permitirá a los dispositivos dentro de la red local conectarse entre sí. En la solución propuesta la plataforma IoT se aloja dentro del microprocesado, es decir, como servidor web embebido que se encarga de gestionar los datos recibidos por parte de los sensores IoT dentro de la red local. Para realizar esto, se hará uso de dispositivos IoT personalizados dentro de Packet Tracer que sean los que generen las lecturas del entorno físico. Por otro lado, el servidor se alojará en una SBC (Single Board Computer) que permite porgramar el servidor embebido. Además se conectara un teléfono móvil y una laptop a la red, para garantizar el acceso desde estos dispositivos portátiles. De esta manera la red consistirá de un gateway que actua como el nodo central de la red, al cual se conectaran los dispositivos IoT, la SBC con el servidor web embebido, y los dispositivos portátiles como el celular y laptop.

