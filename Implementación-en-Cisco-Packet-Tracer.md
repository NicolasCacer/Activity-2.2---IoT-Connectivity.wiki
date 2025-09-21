# Nodos de la red

Los elementos implementados en Cisco Packet Tracer para esta simulación son:

- WLAN Alcaldía  
  - IoT Board #1 (SBC con sensores y actuadores)  
  - IoT Board #2 (SBC con sensores y actuadores)  
  - IoT Board #3 (SBC con servicio MQTT Broker)  
  - Access Point inalámbrico  
  - Router de la Alcaldía  
  - Laptop conectada por Wi-Fi  
  - Smartphone conectado por Wi-Fi  

- Internet  
  - Cloud (proveedor de servicios de Internet)  

- Oficina Remota (Gobernación)  
  - Router remoto  
  - Access Point inalámbrico  
  - PC administrativo conectado por Ethernet  
  - Laptop conectada por Wi-Fi  
  - Smartphone conectado por Wi-Fi  

# Medios de comunicación

- Conexiones cableadas (Ethernet)  
  - Router Alcaldía ↔ Access Point Alcaldía  
  - Router Alcaldía ↔ Cloud
  - Cloud ↔ Router Oficina Remota
  - Router Oficina Remota ↔ Access Point Oficina Remota  
  - Access Point Oficina Remota ↔ PC Administrativo

- Conexiones inalámbricas (Wi-Fi)  
  - IoT Boards ↔ Access Point Alcaldía  
  - Laptop Alcaldía ↔ Access Point Alcaldía  
  - Smartphone Alcaldía ↔ Access Point Alcaldía  
  - Laptop Oficina Remota ↔ Access Point Oficina Remota  
  - Smartphone Oficina Remota ↔ Access Point Oficina Remota  

# Programación de los elementos

## Dispositivos IoT

### IoT Board #1 (sensores/actuadores - nodo 1)
```c
// Código del dispositivo
