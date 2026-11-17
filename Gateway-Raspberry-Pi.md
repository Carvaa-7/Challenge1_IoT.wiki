## Componentes

- **Mosquitto** (broker, puerto 1883) en la Pi.
- **Gateway en Python** (`gateway_hydrosentry_v4_stem.py`, librería paho-mqtt): se suscribe a la telemetría, guarda en SQLite, ejecuta la IA local y publica a Ubidots.
- **Variables de entorno** para el token de Ubidots (nunca va en el código) y el período de publicación a la nube.

## Base de datos SQLite

| Tabla | Campos principales |
|---|---|
| `lecturas` | id, ts, nivel, peso, temp, hum, lux, presión, riesgo, estado, evap, raw |
| `analisis` | id, ts, pendiente, min_a_critico, anomalía, z, mensaje |
| `eventos` | id, ts, tipo, detalle |

Tipos de evento registrados: `esp32_online`, `esp32_offline`, `cambio_estado`, `anomalia` y `silenciar_desde_dashboard`.

## Diagrama de secuencia

```mermaid
sequenceDiagram
  participant E as ESP32
  participant B as Mosquitto
  participant G as Gateway
  participant D as SQLite
  participant U as Ubidots
  E->>B: telemetria cada 2 s
  B->>G: mensaje
  G->>D: guarda lectura
  G->>G: IA local
  G->>D: guarda analisis
  G->>U: publica 8 variables cada 200 s
  U-->>G: interruptor silenciar = 1
  G->>D: evento silenciar_desde_dashboard
  G->>B: control silenciar
  B->>E: control silenciar
  G->>U: restablece el interruptor a 0
```

## Detección de caídas

El ESP32 publica `offline` como última voluntad. Con un intervalo de keepalive de 15 s, el broker detecta la desconexión sin cierre limpio alrededor de 1,5 veces ese intervalo. El gateway registra `esp32_offline` y, al volver, `esp32_online`. Medido: 23 s (ver *Resultados y Análisis*, sección 14.3).

## Puesta en marcha

```
python3 -m venv ~/venv && source ~/venv/bin/activate
pip install paho-mqtt
export UBIDOTS_TOKEN="(token de Ubidots, nunca se sube al repositorio)"
python3 gateway_hydrosentry_v4_stem.py
```

Sin token, el gateway funciona solo en local (MQTT, SQLite e IA).