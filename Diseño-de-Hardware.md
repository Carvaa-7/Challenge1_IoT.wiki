## 4.1 Lista de componentes

| Componente | Función | Interfaz |
|---|---|---|
| ESP32 DevKit | Microcontrolador, WiFi, MQTT | — |
| HC-SR04 | Nivel de agua por ultrasonido | TRIG / ECHO |
| Celda de carga + HX711 | Peso del tanque | DOUT / SCK (24 bits) |
| BME280 | Temperatura, humedad, presión | I2C, dirección 0x76 |
| BH1750 | Luz (lux) | I2C |
| LCD 16×2 en modo paralelo | Estado en sitio | 6 pines |
| 4 LED (verde, amarillo, naranja, rojo) | Semáforo del estado | 4 pines + resistencias |
| Buzzer | Alarma sonora | 1 pin |
| Módulo relé + bomba | Recirculación de agua | 1 pin |
| Raspberry Pi 5 | Gateway | WiFi |

## 4.2 Tabla de pines (tomada del firmware)

| Función | GPIO | Observación |
|---|---|---|
| I2C SDA (BME280 y BH1750) | 25 | Bus compartido |
| I2C SCL | 26 | |
| HC-SR04 TRIG | 27 | |
| HC-SR04 ECHO | 34 | Pin de solo entrada |
| HX711 DOUT | 35 | Pin de solo entrada |
| HX711 SCK | 14 | Antes en GPIO 2; se movió por un conflicto al subir el código |
| Buzzer | 12 | |
| Relé de la bomba | 13 | |
| LCD RS / E | 15 / 2 | |
| LCD D4 / D5 / D6 / D7 | 4 / 16 / 17 / 5 | |
| LED verde (NORMAL) | 18 | |
| LED amarillo (PREVENTIVO) | 19 | |
| LED naranja (ALTO) | 21 | |
| LED rojo (CRÍTICO) | 22 | |

## 4.3 Esquemático

<img width="1768" height="1066" alt="esquema_conexiones" src="https://github.com/user-attachments/assets/af8e0472-6381-4dbe-aa21-e1300cfccfeb" />


Diagrama de conexiones generado a partir de la tabla de pines del firmware. `[COMPLETAR: si el profesor pide un esquemático formal con resistencias y alimentación, redibujarlo en Fritzing o KiCad usando este diagrama como base.]`

## 4.4 Fotos del prototipo

`[COMPLETAR: arrastrar aquí las fotos del prototipo (frente, lado, conexiones, LCD y LEDs encendidos).]`

## 4.5 Geometría y calibración

- Tanque: 14 cm de diámetro, área de 153,9 cm².
- Altura del sensor sobre la base: 10,54 cm. Límite operativo del nivel: 5,44 cm (80 %), para proteger la celda de carga.
- Calibración del HX711: factor 634,3359 (con una masa de referencia de 100 g).
- El firmware **no hace tara al arrancar**: asume que el tanque está lleno (561 g) en el arranque y fija ese valor como referencia. Por eso el tanque debe estar lleno y quieto al encender o reiniciar el ESP32.

## 4.6 Consumo y autonomía

`[COMPLETAR]` **No se alcanzó a medir el consumo** durante las sesiones de laboratorio. Se reporta como limitación y se da una estimación de diseño con valores de hoja de datos, marcada como estimación:

| Elemento | Corriente típica (hoja de datos) |
|---|---|
| ESP32 con WiFi activo | `[VERIFICAR]` ~80 a 240 mA |
| Sensores y LCD | `[VERIFICAR]` decenas de mA |

Si se alimenta por red eléctrica o USB, la autonomía no es una restricción del prototipo. Para una versión con batería, medir el consumo real con un medidor USB es trabajo pendiente.