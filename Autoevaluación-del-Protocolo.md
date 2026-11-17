# Autoevaluación del Protocolo de Pruebas

## Fortalezas del protocolo aplicado

- Se calibraron los dos sensores críticos (HC-SR04 y HX711) contra referencias físicas conocidas (regla y báscula de precisión), reportando error cuantificado en vez de "ajustar a ojo".
- El proceso de calibración de la celda de carga documenta explícitamente un **fallo real** (torsión mecánica) y su corrección, en vez de ocultar el primer intento fallido — se considera evidencia más honesta y trazable que presentar solo el resultado final.
- Se probaron condiciones límite reales del sistema (pérdida de WLAN, discrepancia entre sensores, lecturas inválidas) y no solo el "camino feliz".

## Limitaciones identificadas

- La calibración de la celda de carga se hizo hasta un máximo de 402g, mientras el rango de operación real del modelo a escala puede acercarse a 100g en el punto de máximo llenado tras la corrección del peso real medido — el rango calibrado cubre con holgura el rango de uso, pero no se calibró en el extremo superior original (cercano a 1kg, capacidad máxima de la celda).
- La ventana de evapotranspiración de producción (24h) no pudo validarse en tiempo real dentro del cronograma del proyecto; se validó la lógica de cálculo con una ventana acelerada (minutos), pero no se contrastó contra 24h reales de datos de campo.
- El consumo energético/autonomía no se midió con instrumentación dedicada (pendiente como trabajo futuro).
- Las pruebas de robustez de WLAN se hicieron en banco (laboratorio), no en condiciones de campo con la variabilidad de señal esperada en un sitio real como el embalse de Tominé.

## Riesgo de falsos positivos/negativos

- El escalamiento climático (+25 puntos si `IEE > 0.7` y riesgo base ≥25%) fue diseñado para no dispararse cuando el riesgo base es Normal, minimizando falsos positivos por clima cuando el nivel de agua aún es saludable — validado explícitamente en el banco de pruebas.
- La priorización del sensor de nivel sobre el de peso ante discrepancia reduce el riesgo de falsos positivos causados por interferencia mecánica accidental sobre la celda de carga (confirmado como una fuente real de error en las pruebas de banco).

## Conclusión de la autoevaluación

El protocolo cubre los elementos mínimos exigidos (calibración, emulación acelerada, validación de fusión, notificación, robustez, repetibilidad), con evidencia cuantitativa para las dos variables más críticas del sistema (nivel y peso). Las limitaciones identificadas no invalidan el prototipo, pero delimitan claramente qué queda pendiente de validar en un despliegue de campo real — documentado también en [[Conclusiones, Retos y Trabajo Futuro]].


---

## Challenge #3

<!-- JC:autoeval:start -->
**Juan Camilo — hardware y validación.** Armé y calibré el prototipo (sensores, celda de carga, LCD, LEDs y buzzer) y fui quien lo validó con pruebas reales: agua medida con jeringa, una captura de 57 horas y la comparación contra el estado esperado. Lo que más aprendí fue que un sensor que parece bien calibrado puede desviarse: la celda de carga cambió con la temperatura (r = −0,80) y con el movimiento del prototipo, y eso me obligó a replantear qué medir con el peso y qué con el ultrasonido. Lo que más me costó fue el tiempo con el kit prestado y que algunas pruebas, como el consumo y la tabla del HC-SR04 contra regla, no alcanzaron a hacerse. Con más tiempo habría medido el consumo, compensado el peso por temperatura y hecho las pruebas de estados con más niveles. Las evidencias están en la página de resultados: la matriz de 165 de 168 lecturas correctas y las gráficas de la captura.
<!-- JC:autoeval:end -->

*David — firmware, MQTT, fusión e IA.* Aprendí a diseñar el firmware por tareas con FreeRTOS, de modo que la lectura de sensores, la publicación MQTT y el tablero local no se bloqueen entre sí. También aprendí a usar el keepalive (15 s) y el Last Will de MQTT para que el gateway detecte la caída del dispositivo: lo marca desconectado 23 s después de la última lectura y se reconecta solo en unos 17 s. Lo que más me costó fue la fusión de las dos medidas del nivel: la celda de carga se desvía con la temperatura y no hace tara al arrancar (se usa una referencia fija de 561 g), así que tuve que usar el promedio de ambos sensores y, si difieren más de 20 puntos, tomar el peor caso. También me costó calibrar la IA local: con σ = 0,3 detectó los 31 cambios bruscos (0 falsos negativos, F1 = 0,939), pero con 4 falsos positivos en el punto de recuperación. Si lo repitiera, compensaría el peso por temperatura desde el inicio y activaría la autenticación en Mosquitto antes de las pruebas. La evidencia está en los resultados del Challenge #3 (165 de 168 estados correctos, 98,2 %), en la prueba de desconexión y en la captura de 57 horas que mostró la correlación peso-temperatura (r = −0,80; −5,4 g/°C).
*Sofy — gateway y nube.* Aprendí a montar un gateway completo en una Raspberry Pi 5: un broker Mosquitto, una base de datos SQLite con las lecturas, la IA local y el envío a Ubidots, de modo que todo funcione aunque la nube falle. También aprendí a cuidar los límites de un plan gratuito: Ubidots STEM permite 4 000 puntos al día y 100 correos al mes, por lo que el gateway publica cada ~200 s y las alertas se limitan a los cambios de estado. Lo que más me costó fue el camino de vuelta para silenciar la alarma desde la nube (Ubidots → gateway → MQTT → ESP32) y la depuración de la cadena completa cuando una parte no respondía. Si lo repitiera, habilitaría desde el principio la autenticación y TLS en MQTT y rotaría el token de Ubidots. La evidencia es la medición de latencias (guardado en el gateway ≈ 21 ms, llegada a Ubidots ≈ 191 ms), el correo de alerta que llegó en menos de 1 minuto y el silenciado remoto del buzzer que se ve en el video.

