# Requisitos y Restricciones de Diseño

## Restricciones técnicas

| Restricción | Descripción | Cómo se abordó |
|---|---|---|
| Microcontrolador único | Todo el procesamiento (sensores, fusión, servidor web, alarma) corre en un solo ESP32 | Arquitectura multitarea con FreeRTOS: sensores en core 0, servidor web + lógica en core 1, sin `delay()` bloqueante en el loop principal |
| Alimentación mixta 3.3V/5V | BME280/BH1750 son de 3.3V; HC-SR04, HX711 y LCD funcionan mejor/requieren 5V | Uso de divisor de voltaje 1kΩ/2kΩ en el ECHO del HC-SR04; alimentación segregada por nivel de voltaje según componente |
| GPIOs limitados y con restricciones de boot | El ESP32 tiene pines "strapping" (GPIO0, 2, 12) y pines de solo-entrada (34-39) | Distribución de pines organizada por zona física de la placa, evitando strapping pins en señales activas durante el arranque, y aprovechando pines de solo-entrada para señales que solo se leen (ECHO, DOUT del HX711) |
| Capacidad de la celda de carga (1kg) | La celda soporta hasta ~1.5kg antes de riesgo de daño permanente | Se eligió un modelo a escala de laboratorio (tanque 14cm⌀ × 8cm) con tope operativo al 80% de llenado (~NIVEL_MAX_CM), protegiendo la celda |

## Restricciones económicas

- Uso de componentes ya adquiridos por el equipo desde el Challenge #1 (evitando recompra), incluyendo transistores 2N2222 y diodos 1N4007 disponibles, que se evaluaron como alternativa antes de decidir usar un módulo relé dedicado.
- Se descartó el uso del sensor de flujo YF-S201 (ya comprado) al confirmar que no es una variable exigida por la rúbrica del Challenge #2, priorizando el tiempo de desarrollo en lo evaluado.

## Restricciones de espacio y escalabilidad

- Carcasa diseñada en 5 zonas funcionales independientes (ventana de luz para BH1750, rejilla de ventilación tipo "radiation shield" para BME280, panel frontal para LCD/LEDs/buzzer sin botones físicos, compartimento sellado para ESP32/electrónica, compartimento aparte para el HX711 junto a la celda de carga para minimizar longitud de cable analógico).
- El diseño modular de pines (agrupados por lado físico de la placa) facilita escalar el sistema agregando sensores adicionales sin reorganizar todo el cableado.
- El prototipo opera a escala de laboratorio, representando el comportamiento de un cuerpo de agua real como el **embalse de Tominé**; escalar a un despliegue real requeriría ajustar las constantes físicas (área, altura máxima) pero no la lógica de sensado/fusión.

## Restricciones temporales

- Cronograma ajustado dependiente de la impresión 3D de la carcasa (a cargo de un tercero externo al equipo), lo que obligó a paralelizar: desarrollo y prueba de firmware en banco abierto mientras se esperaba el modelado/impresión, y ensamblaje final una vez recibida la carcasa.

## Requisitos funcionales cubiertos

- Medición de nivel, peso, temperatura, humedad, presión y luz.
- Lógica de fusión con una única escala de riesgo (0-100%, 4 estados).
- Modelo de evapotranspiración con validación cruzada.
- Doble medio de visualización (LCD + web).
- Alarma física no bloqueante con opción de silencio remoto.
- Actuador (bomba) controlable remotamente.
- Autenticación en el acceso al tablero web.
- Reconexión automática de WiFi (robustez ante caída de la WLAN).

---

<!-- JC:requisitos:start -->
## Requisitos y restricciones del Challenge #3

### Requisitos funcionales

| ID | Requisito | Cómo se verificó |
|---|---|---|
| RF1 | Medir nivel, peso, temperatura, humedad, presión y luz | Tablero local y base de datos |
| RF2 | Clasificar el riesgo en 4 estados | Matriz de estados con agua real |
| RF3 | Alarma local: 4 LEDs, LCD y buzzer | Pruebas con agua real y video |
| RF4 | Enviar telemetría por MQTT cada 2 s | Gateway y base de datos |
| RF5 | Guardar histórico en SQLite | Tabla `lecturas` |
| RF6 | Detectar anomalías y tendencia | Matriz de confusión de la IA |
| RF7 | Tablero global con acceso restringido | Ubidots |
| RF8 | Correo a las autoridades en riesgo alto | Prueba real, menos de 1 min |
| RF9 | Silenciar el buzzer desde la nube | Prueba real con el buzzer |
| RF10 | Tablero local sin depender de internet | El ESP32 sirve el tablero |

### Restricciones

| Tipo | Restricción | Consecuencia en el diseño |
|---|---|---|
| Conectividad | El ESP32 solo usa WiFi de 2,4 GHz | Se usó el hotspot de un celular en 2,4 GHz en el laboratorio |
| Plataforma | Ubidots STEM: 10 variables por dispositivo, 4 000 puntos por día, 1 solicitud por segundo, 1 dashboard con 10 widgets, 1 mes de retención, 100 correos al mes | Se publican 8 variables cada 200 s por defecto (3 456 puntos al día) |
| Hardware | Kit de la Raspberry Pi prestado por ventanas de tiempo | Todo el código y la configuración van al repositorio |
| Mecánica | Celda de carga de baja capacidad; tanque de 560 mL | El peso máximo del tanque es 560 g |
| Eléctrica | El ESP32 trabaja a 3,3 V y sus pines no toleran 5 V; el LCD usa 5 V | El HC-SR04 se alimenta con los 3,3 V del ESP32, así que su señal ECHO sale a 3,3 V y no hace falta divisor de voltaje. A 3,3 V el sensor es menos robusto (ver las 12 lecturas sin eco de la captura de 57 h) |
| Pines | GPIO 34 y 35 son solo entrada; GPIO 2, 5, 12 y 15 son pines de arranque (strapping) | ECHO y DOUT en pines de solo entrada; el LCD y el buzzer usan pines de arranque y el equipo arranca bien |
| Tiempo | Entrega el 16 de noviembre y sustentación el 19 | Se priorizó la cadena completa antes que los extras |
| Seguridad | Mosquitto sin autenticación en el laboratorio | Solo en red local; ver la página de seguridad |
<!-- JC:requisitos:end -->
