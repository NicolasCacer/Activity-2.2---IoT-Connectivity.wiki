## Contexto del Problema IoT

En mayo de 2025, las fuertes lluvias en municipios de la Sabana Centro (Tabio y Cajicá, Cundinamarca) provocaron deslizamientos de tierra, colapsos viales y afectaciones a miles de familias. Al menos 50 viviendas resultaron dañadas, más de 2.200 familias fueron damnificadas y 19 municipios quedaron en alerta roja.  

La detección temprana de deslizamientos es crucial para minimizar daños y proteger comunidades en zonas de riesgo. Para ello, se requiere un monitoreo continuo de taludes (pendientes de tierra), midiendo variables críticas como:  

- Inclinación y desplazamiento del terreno  
- Presión del agua y humedad del suelo  
- Intensidad de lluvia  
- Vibraciones o actividad sísmica  
- Temperatura  

El objetivo es identificar señales de inestabilidad y emitir alertas tempranas que permitan a las autoridades actuar a tiempo.  

## Propuesta de Solución IoT

Las autoridades locales plantean implementar un sistema IoT de monitoreo en tiempo real, con estas características principales:  

- Conectividad mediante WLAN (Wi-Fi) local ofrecida por la Alcaldía  
- Un tablero de control web embebido en un microcontrolador (ej. ESP32) accesible solo desde la red Wi-Fi local  
- Visualización de valores actuales e históricos y recepción de notificaciones de alertas  
- Notificación in situ con alarma sonora/visual y acceso desde la WLAN  
- Restricciones técnicas:  
  - Uso de microcontroladores (ESP32, Arduino, Intel Galileo)  
  - Medición desde interrupciones o hilos paralelos  
  - Tablero de control sin uso de MQTT

## Objetivo actividad

El objetivo de esta actividad es diseñar y validar el componente de conectividad de una aplicación IoT. Para ello se debe:

- Identificar el proceso a mejorar mediante IoT y justificar su beneficio.  
- Seleccionar el tipo de red que soporte la aplicación, considerando el ecosistema IoT y una plataforma adecuada.  
- Investigar y aplicar protocolos de red relevantes, incorporando el uso de MQTT y explicando su pertinencia.  
- Implementar y validar el diseño en Cisco Packet Tracer, conectando dispositivos, configurando la red y probando la comunicación entre ellos.  
- Documentar el diseño y la validación en un wiki, incluyendo diagramas, explicación de protocolos y resultados de pruebas.  
- Elaborar un video de 5 minutos que presente el diseño y la validación realizada en Cisco Packet Tracer.  

# Desarrollo de la propuesta

Para diseñar y validar la conectividad de la solución propuesta se realizó el siguiente desarrollo de la solución en las secciones a continuación:
- [Identificación de proceso](https://github.com/NicolasCacer/Activity-2.2---IoT-Connectivity/wiki/Identificaci%C3%B3n-y-Tipo-de-Red#identificaci%C3%B3n-del-proceso)
- [Topología de red de comunicación](https://github.com/NicolasCacer/Activity-2.2---IoT-Connectivity/wiki/Identificaci%C3%B3n-y-Tipo-de-Red#tipo-de-red)
- [Protocolos de red](https://github.com/NicolasCacer/Activity-2.2---IoT-Connectivity/wiki/Protocolos-de-Comunicaci%C3%B3n-de-Red)
- [Implementación en Cisco Packet Tracer](https://github.com/NicolasCacer/Activity-2.2---IoT-Connectivity/wiki/Implementaci%C3%B3n-en-Cisco-Packet-Tracer)
- [Validación del diseño](https://github.com/NicolasCacer/Activity-2.2---IoT-Connectivity/wiki/Validaci%C3%B3n-de-Dise%C3%B1o)

Adicionalmente se realizó la asignación de roles en las actas de trabajo que se encuentran a continuación:
- [Acta_1_Actividad_2_2.docx](https://github.com/user-attachments/files/22455048/Acta_1_Actividad_2_2.docx)
- [Acta_2_Actividad_2_2.docx](https://github.com/user-attachments/files/22455051/Acta_2_Actividad_2_2.docx)

Por útimo, el siguiente video resume y sintetiza todo el trabajo realizado de manera breve y sencilla.
- [link video](https://www.youtube.com/)

# Referencias

>[1] A. Gerodimos, L. Maglaras, M. A. Ferrag, N. Ayres, and I. Kantzavelou, “IoT: Communication protocols and security threats,” Internet of Things and Cyber-Physical Systems, vol. 3, pp. 1–13, Jan. 2023, doi: 10.1016/j.iotcps.2022.12.003.

>[2] D. Soni and A. Makwana, “A survey on MQTT: A protocol of Internet of Things (IoT),” in Proc. Int. Conf. Telecommunication, Power Analysis and Computing Techniques (ICTPACT), vol. 20, Apr. 2017.

>[3] N. Aguirre, N. Aranda, and N. Balich, “Seguridad en el envío de mensajes mediante protocolo MQTT en IoT,” INNOVA UNTREF. Revista Argentina de Ciencia y Tecnología, 2019.

