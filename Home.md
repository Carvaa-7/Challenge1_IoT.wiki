# HydroSentry — Challenge #3

Universidad de La Sabana · Internet de las Cosas 2026-2

**Equipo:** Juan Camilo Estévez Otálora (hardware y validación), David Carvajal Velandia (firmware, MQTT, fusión e IA) y Sofy Alejandra Prada Murillo (gateway y nube).

## Summary

HydroSentry is a low-cost IoT system that monitors the water level of a tank and warns before it becomes critical. An ESP32 reads an ultrasonic sensor, a load cell, a temperature/humidity/pressure sensor and a light sensor. Two independent level measurements are fused with an environmental stress index into a risk value with four states: NORMAL, PREVENTIVE, HIGH and CRITICAL. On site, four LEDs, an LCD and a buzzer show and sound the state, and the ESP32 serves a local web dashboard that keeps working without internet.

The ESP32 publishes its readings every two seconds over MQTT to a Mosquitto broker on a Raspberry Pi 5, which acts as the gateway. The gateway stores every reading in SQLite, runs a local anomaly-detection and trend-estimation module, and forwards the data to Ubidots in the cloud. In the cloud, authorities see a dashboard, receive an e-mail when the risk becomes HIGH, and can silence the physical alarm remotely; the command travels back through Ubidots, the gateway and MQTT to the ESP32.

We validated the system with real water. Removing known volumes with a syringe, the system reported the expected state in 165 of 168 readings (98.2 %). The device is detected as offline 23 s after its last reading. The main limitation found is that the load cell drifts with temperature, so the level relies mainly on the ultrasonic sensor.

## Resumen

HydroSentry monitorea el nivel de agua de un tanque y avisa antes de que llegue a un estado crítico. Un ESP32 mide nivel (ultrasonido), peso (celda de carga), temperatura, humedad, presión y luz; fusiona las dos medidas del nivel con un índice de estrés ambiental y clasifica el riesgo en cuatro estados. Los datos viajan por MQTT a una Raspberry Pi 5 (gateway) que los guarda en SQLite, analiza tendencias y anomalías y los publica en Ubidots, donde las autoridades ven el tablero, reciben un correo en riesgo alto y pueden silenciar la alarma física a distancia.

## Documentación

- [[Contexto y Problema]]
- [[Requisitos y Restricciones]]
- [[Arquitectura de la Solución]]
- [[Diseño de Hardware]]
- [[Firmware del ESP32]]
- [[Variables Ambientales y Lógica de Fusión]]
- [[Gateway Raspberry Pi]]
- [[Nube, Seguridad y Notificaciones]]
- [[IA Local en el Gateway]]
- [[Estándares de Ingeniería]]
- [[Modelo de Negocio]]
- [[Resultados y Análisis]]
- [[Autoevaluación del Protocolo]]
- [[Conclusiones, Retos y Trabajo Futuro]]
- [[Uso de Inteligencia Artificial]]
- [[Roles del Equipo]]
- [[Referencias]]
- [[Anexos]]

**Video de la entrega (máx. 5 min):** `[PEGAR enlace del video]`
