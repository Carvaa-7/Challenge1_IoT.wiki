## Tareas (FreeRTOS)

El firmware usa los dos núcleos del ESP32.

| Tarea | Núcleo | Qué hace |
|---|---|---|
| `TareaSensores` | 0 | Lee los sensores y los guarda en una estructura protegida por mutex |
| `loop()` | 1 | Fusión cada 2 s, histórico cada 5 s, LCD cada 3 s, tablero web y alarma |
| `MQTT` | 0 | Conexión, publicación de telemetría cada 2 s, recepción de `control`, última voluntad |
| `Logger` | 0 | Guarda una fila por minuto en un CSV en la memoria flash (LittleFS) |

```mermaid
flowchart TD
  A["TareaSensores<br/>nucleo 0"] -- "datos protegidos por mutex" --> B["loop<br/>nucleo 1"]
  B --> C["calcularFusion"]
  C --> D["actualizarAlarma<br/>LEDs y buzzer"]
  C --> E["actualizarLCD"]
  C --> F["Servidor web local"]
  C -- "estado y telemetria" --> G["Tarea MQTT<br/>nucleo 0"]
  C -- "fila cada 60 s" --> H["Tarea Logger<br/>CSV en LittleFS"]
  G -- "control: silenciar" --> D
```

## Máquina de estados del riesgo

```mermaid
stateDiagram-v2
  [*] --> NORMAL
  NORMAL --> PREVENTIVO: riesgo >= 25
  PREVENTIVO --> NORMAL: riesgo < 25
  PREVENTIVO --> ALTO: riesgo >= 50
  ALTO --> PREVENTIVO: riesgo < 50
  ALTO --> CRITICO: riesgo >= 75
  CRITICO --> ALTO: riesgo < 75
```

Comportamiento de la alarma por estado:

| Estado | LED | Buzzer |
|---|---|---|
| NORMAL | verde | apagado |
| PREVENTIVO | amarillo | beep corto cada 4 s |
| ALTO | naranja | beep cada 1 s |
| CRÍTICO | rojo | beep cada 300 ms (casi continuo) |

El silencio (desde el tablero local o desde la nube) apaga el buzzer por 10 minutos; después se reactiva solo.

## MQTT, reconexión y mDNS

- Cliente PubSubClient con identificador `hydrosentry-esp32`, puerto 1883.
- **Última voluntad:** `offline` retenido en `hydrosentry/esp32/estado`. Al conectar, publica `online`.
- Reintento de conexión cada 10 s.
- La Pi se resuelve por **mDNS** (`hydrosentry.local`); si falla, se usa una IP fija de respaldo.
- WiFi con dos redes configuradas (casa y hotspot del laboratorio) mediante `WiFiMulti`.

## Registro local y tablero web

- Un CSV con una fila por minuto (fecha, uptime, temperatura, humedad, presión, luz, distancia, nivel, peso, riesgo, estado, escalado, ET0, evaporación calculada y medida, bomba), con protección si queda poco espacio libre.
- Endpoints: el tablero en `/`; el CSV (`/api/log`, `/api/log/info`) con autenticación HTTP Basic; el borrado del registro exige confirmación explícita.