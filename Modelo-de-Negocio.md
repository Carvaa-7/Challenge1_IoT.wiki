## Propuesta de valor

Monitoreo de nivel de agua de bajo costo, con alerta temprana y control remoto de la alarma, para quienes hoy dependen de una inspección manual.

## Segmentos de clientes

- Acueductos rurales y juntas de acción comunal en la Sabana Centro.
- Distritos de riego y pequeños productores con tanques o reservorios.
- Administraciones municipales y operadores de embalses pequeños.

## Canales y relación

Venta directa e instalación local; tablero web en la nube con acceso por usuario; soporte remoto.

## Ingresos

| Fuente | Descripción |
|---|---|
| Venta del equipo | Dispositivo sensor con alarma local |
| Suscripción mensual | Tablero en la nube, alertas por correo y almacenamiento del histórico |
| Servicio | Instalación y mantenimiento |

## Costos del prototipo

`[VERIFICAR: reemplazar los valores estimados por los de las facturas reales del equipo]`

| Componente | Costo estimado (COP) |
|---|---|
| ESP32 DevKit | 35 000 a 45 000 |
| Celda de carga + HX711 | ~15 000 |
| HC-SR04 | ~8 000 |
| BME280 | ~25 000 |
| BH1750 | ~12 000 |
| LCD 16×2, LEDs, buzzer, resistencias, cables | ~30 000 |
| **Subtotal sensor (sin gateway)** | **~125 000 a 135 000** |
| Raspberry Pi 5 y accesorios (un gateway puede atender varios sensores) | `[COMPLETAR]` |

Costos recurrentes: nube. El plan gratuito de Ubidots (STEM) es para uso educativo; una versión comercial requiere un plan pago o una plataforma propia (Mosquitto, base de datos y tablero propios). `[COMPLETAR con el precio del plan de Ubidots]`

## Riesgos y alternativas

- **Alternativas existentes:** sensores comerciales de nivel con telemetría celular (más caros).
- **Riesgos:** conectividad en zonas rurales, mantenimiento de la celda de carga (se desvía con la temperatura) y seguridad del broker.
- **Mitigación:** el dispositivo mantiene la alarma local aun sin conexión; versión futura con LoRa o red celular.