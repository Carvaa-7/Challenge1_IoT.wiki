Se listan solo los estándares que realmente se usaron.

| Estándar | Dónde se usa |
|---|---|
| MQTT 3.1.1 (OASIS y ISO/IEC 20922:2016) | Telemetría, control, última voluntad y retención |
| IEEE 802.11 | Conexión WiFi del ESP32 y de la Pi |
| I2C (NXP UM10204) | Bus del BME280 y el BH1750 |
| RFC 7617 (HTTP Basic) | Autenticación del CSV del tablero local |
| RFC 6762 (mDNS) | Descubrimiento de `hydrosentry.local` |
| IEEE 2413-2019 | Marco de arquitectura IoT: dispositivo, gateway y nube |

**Prácticas de ingeniería:** control de versiones en el repositorio, claves fuera del código, validación con datos reales y reporte de limitaciones.

**Estándares recomendados para una versión de producción (no implementados):** TLS para MQTT y HTTP, y una norma de seguridad para sistemas de control industrial como IEC 62443.