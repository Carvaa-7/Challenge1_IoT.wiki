# Conclusiones, Retos y Trabajo Futuro

## Conclusiones

- Es posible construir un sistema de monitoreo hídrico predictivo (no solo reactivo) con componentes de bajo costo, combinando sensado redundante con un modelo físico-climático (Hargreaves-Samani) validado por balance de masa contra la medición real.
- La arquitectura multitarea de FreeRTOS en el ESP32 permite atender simultáneamente sensado en tiempo real y un servidor web sin comprometer la responsividad de ninguno de los dos, siempre que se evite el bloqueo por `delay()`.
- La calidad de una medición no depende solo del factor de calibración electrónico: el montaje mecánico de un sensor de fuerza (celda de carga) puede introducir errores tan grandes o mayores que el ruido electrónico, y debe validarse explícitamente.
- El prototipo a escala de laboratorio demuestra que la lógica desarrollada es conceptualmente escalable a un cuerpo de agua real como el **embalse de Tominé**, sujeto a ajustar las constantes físicas del modelo a la geometría y escala reales.

## Retos presentados durante el desarrollo

- Diagnóstico de fallas intermitentes de subida de firmware por conflicto entre un GPIO de "strapping" (GPIO2) y un periférico activo (HX711), que se manifestaba como errores genéricos de "ruido en el flujo serial".
- Coordinación de tiempos con el modelado e impresión 3D de la carcasa (a cargo de un colaborador externo al equipo), que condicionó cuándo se pudo iniciar la integración física final.
- Corrección de un error mecánico (no eléctrico) en el montaje de la celda de carga, que requirió dos rondas completas de calibración.
- Determinar, con el tiempo disponible, qué variables/actuadores adicionales (como el sensor de flujo YF-S201) aportaban valor real frente a la rúbrica y cuáles no ameritaban la inversión de tiempo restante.

## Trabajo futuro

- Migrar el cableado de protoboard/perfboard a una PCB dedicada, para mayor robustez mecánica y eléctrica del prototipo.
- Validar el modelo de evapotranspiración con una ventana real de 24 horas en condiciones de campo (no solo en banco de pruebas acelerado).
- Medir consumo energético real y evaluar alimentación por batería/panel solar para un despliegue autónomo en campo.
- Evaluar la incorporación del sensor de flujo (YF-S201) si en una fase futura se requiere medir volumen de recirculación real, no solo controlar encendido/apagado de la bomba.
- Ampliar las pruebas de robustez de WiFi a condiciones reales de campo.
- Explorar un despliegue piloto a escala real en el **embalse de Tominé** u otro cuerpo de agua similar, adaptando los sensores (nivel y peso) a la geometría de un embalse real.


---

## Challenge #3

<!-- JC:concl:start -->
**Juan Camilo.** La validación con agua real mostró que el sistema clasifica bien el riesgo (165 de 168 lecturas, 98,2 %) y que combinar el ultrasonido con la celda de carga compensa los errores de cada uno. Pero la celda de carga se desvía con la temperatura, así que para una versión de producción hay que compensarla o apoyarse más en el ultrasonido.
<!-- JC:concl:end -->


*David.* El firmware por tareas y el protocolo MQTT con keepalive y Last Will resultaron confiables: el gateway detecta la caída del dispositivo en 23 s y este se reconecta solo en unos 17 s, como se midió en la prueba de fallo. La IA local detectó todos los cambios bruscos de 8 puntos o más (31 verdaderos positivos, 0 falsos negativos, F1 = 0,939).

*Sofy.* El gateway permitió que el sistema siga funcionando en local y aun así avise a las autoridades por la nube: los datos se guardan en SQLite en ~21 ms y llegan a Ubidots en ~191 ms, el correo de alerta llegó en menos de 1 minuto, y el interruptor «Silenciar alarma» del tablero detuvo el buzzer a través de Ubidots, el gateway y MQTT.

*Conclusión del equipo.* Se construyó y validó con agua real una cadena IoT completa, del sensor a la nube. El estado reportado coincidió con el esperado en 98,2 % de las lecturas, el dispositivo detecta su caída en 23 s, y la alarma física se puede silenciar desde la nube. Los límites encontrados (deriva de la celda de carga, cuota de la nube y seguridad del broker) definen el trabajo futuro.

### Limitaciones

- La celda de carga se desvía con la temperatura y tiene un error de pendiente que creció al sacar agua.
- No se midió el consumo ni se hizo la tabla de error del HC-SR04 contra regla.
- El ESP32 fue simulado en las pruebas de latencia (no incluye el tramo WiFi real).
- Mosquitto sin autenticación en el laboratorio.
- Cuota de 4 000 puntos al día de Ubidots STEM, que obliga a publicar cada ~200 s.
- La IA marca también el punto de recuperación tras una anomalía.
- El tablero local no muestra el estado real del silencio: el botón solo cambia al pulsarlo en esa página.

### Trabajo futuro

- Compensar el peso por temperatura y sombrear el sensor.
- Medir el consumo y diseñar la versión con batería o solar.
- Autenticación y TLS en MQTT; contraseña propia en el tablero local.
- Mostrar en el tablero local el estado real del silencio (leyendo el valor desde el ESP32).
- Mejorar la detección de anomalías para ignorar el salto de recuperación.
## Referencias

Ver [[Referencias]].
