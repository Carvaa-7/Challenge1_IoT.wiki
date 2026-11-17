## Tablero global

Un dashboard con 8 widgets: interruptor de silenciar alarma, medidores de riesgo y de nivel del tanque, valores de humedad, presión, temperatura y luz, y una gráfica de nivel y riesgo en el tiempo. El rango de la gráfica se deja en la última hora.

[COMPLETAR: arrastrar aquí las capturas del dashboard con datos reales.]

## Notificación por correo

Un evento de Ubidots envía un correo a las autoridades cuando el riesgo pasa a ALTO o CRÍTICO. Asunto: "HydroSentry: riesgo ALTO/CRÍTICO en el tanque".

- Prueba con el prototipo real: el correo llegó en menos de un minuto (2:25 p. m., con el estado ya en ALTO).
- Límite: el plan STEM incluye 100 correos al mes; el evento se desactiva fuera de las pruebas para no gastar cuota.

## Silenciar la alarma desde la nube

```mermaid
sequenceDiagram
  participant A as Autoridad
  participant U as Ubidots
  participant G as Gateway
  participant E as ESP32
  A->>U: pulsa Silenciar alarma
  U->>G: variable silenciar = 1
  G->>E: topic control, silenciar
  E->>E: silencia el buzzer 10 min
  G->>U: restablece silenciar a 0
```

Se probó con el prototipo real: el comando llegó al gateway y el buzzer se calló.

## Seguridad

| Elemento | Estado actual | Mejora prevista |
|---|---|---|
| Mosquitto | Sin autenticación, solo en red local o hotspot del laboratorio | Usuario y contraseña, ACL por topic y TLS en el puerto 8883 |
| Token de Ubidots | En variable de entorno; nunca en el código ni en capturas | Rotarlo después de la entrega |
| Tablero local del ESP32 | Autenticación HTTP Basic para el CSV y el borrado | Contraseña propia (no la de ejemplo) y HTTPS |
| Claves de WiFi | No se incluyen en el repositorio | Archivo de configuración fuera del control de versiones |
| Acceso al tablero global | [COMPLETAR: cómo se restringe, por usuarios o por enlace compartido, y qué permite cada rol] | |

## Límite del plan gratuito

El plan STEM permite 4 000 puntos al día. Durante una prueba con publicación cada 5 s (8 variables) se agotó la cuota en unos 42 minutos y el tablero dejó de actualizarse, mientras que el tablero local y la base de datos siguieron funcionando. Por eso el período normal es de 200 s (3 456 puntos al día).