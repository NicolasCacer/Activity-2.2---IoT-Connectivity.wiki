# Cumplimiento de requisitos

En la red simulada se includo un dashboard que cumple la función de Plataforma IoT que permite observar los datos en tiempo real de manera agradable y visualmente adecuada. De esta manera, se cumple que el diseño es global en alcance por ser accesible desde internet, y que se vincule con una plataforma IoT que esta fundamentada sobre la aplicación antive de MQTT de Cisco Packet tracer.

<img alt="image" src="https://github.com/user-attachments/assets/b3c3acd6-3e90-4992-bd47-0ba1f1344b96" />


# Funcionamiento adecuado

Para validar que la comunicación fuera la esperada, se valido por medio del modo de simulación cual era el recorrido que llevaban los mensajes de tipo MQTT en el diseño, de lo cual se valido que todos los dispositivos suscritios al tema de `Data` recibien correctamente los paquetes de información. Esto se puede observar en el check verde del simbolo de mensaje morado, al tiempo que el otro paquete se mueve hasta la red remota.

<img width="1492" height="468" alt="image" src="https://github.com/user-attachments/assets/e9ea2721-1b4b-42b0-953c-cc27c150e695" />


# Indicadores de rendimiento

Para validar que la velocidad de comunicación y fiabilidad es la adecuada, se realizaron pruebas con los comandos `ping` para observar si todos los paquetes eran recibidos entre las redes distantes o si el tiempo de comunación era el adecuado. Como se observa en la imagen, la comunicación fue efectiva y con tiempos normales dentro de packet tracer.

<img width="442" height="357" alt="image" src="https://github.com/user-attachments/assets/35d17424-0593-4099-b127-7199dd51caff" />

# Retos encontrados

Uno de los problemas que se encontraron era que inicialmente en lugar de access points se utilizaban gateWays, sin embargo, estos no permitian la comunicación correcta del `ping` y la mensajería MQTT. la dificultad de funcionamiento con el gateway no se pudo resolver y se tuvo que reemplazar el punto de acceso a red inalámbrica por los Acess Point de Cisco, los cuales si permitieron la comunicación adecuada entre todo el diseño. Más allá de esta dificultad, no hubo mayor problema a la hora de validar el funcionamiento correcto.

Ahora bien, otra limitante en el diseño fue que las SBC no tuvieran puertos analógicos, lo cual no permitio el uso de sensores. Sin embargo, se pudo solucionar utilizando las lecturas del ambiente directamente desde las variables ambientales disponibles en cisco. Para poder utilizar los sensores se podría utilizar una MCU (Micro Controller Unit) la cual cuenta con puertos analógicos, pero no permite la instalación de la aplicación nativa de MQTT de cisco.
