# Resultados y Análisis

<!-- JC:r141:start -->
Todas las cifras salen de pruebas reales del equipo (11 y 12 de noviembre de 2026) y de los archivos guardados (`final.db`, `matriz_estados_real.csv`, el CSV de la captura de 57 h y los CSV de latencias y de la matriz de confusión).

## 14.1 Sensores (responsable: Juan Camilo)

Prueba con agua real: se sacaron volúmenes conocidos con una jeringa. La verdad de referencia es el volumen real restante.

| Nivel | Volumen real (mL) | % real | Nivel ultrasonido | Peso (balanza) | Error del peso |
|---|---|---|---|---|---|
| 1 | 561 | 100,0 % | ≈ 98 % | 560 a 561 g | ≈ 0 g |
| 2 | 451 | 80,4 % | 80,3 % | 427 a 428 g | −23 g |
| 3 | 341 | 60,8 % | 62,6 % | 357 → 300 g (aún estabilizando) | −41 g (a 300 g) |
| 4 | 231 | 41,2 % | 50,6 % | 174 a 175 g | −56 g |
| 5 | 57 | 10,2 % | 7,4 % | 19 g | −38 g |

Observaciones:

- El ultrasonido fue más exacto que la balanza en casi todos los niveles. El nivel 4 (+9 puntos) es la mayor diferencia y no la explicamos (hipótesis sin verificar: reflexión en la pared o en la superficie).
- La balanza subestimó el peso y el error creció al sacar agua (parece un error de pendiente de la calibración; no se confirmó). Después de sacar agua tarda en estabilizarse (357 → 300 g en 95 s).
- Mover el prototipo mientras está encendido subió el peso de 561 a 605 g por torsión de la plataforma o movimiento del agua. Volvió a 556–559 g después de apoyarlo plano.
- Los volúmenes salen de una jeringa (± unos mL, sobre todo en el nivel 5, donde se sacó más de lo planeado).

**Limitación:** no se hizo la tabla de error del HC-SR04 contra regla (de 8 a 10 distancias).
<!-- JC:r141:end -->
## 14.2 Estados, fusión e IA (responsable: David)

### Matriz de confusión de estados (agua real)

165 de 168 lecturas correctas: **exactitud 98,2 %**. Las ventanas son de unos 30 a 48 lecturas por nivel.

| Nivel | Volumen (mL) | Estado esperado | n | Acierto | Distribución |
|---|---|---|---|---|---|
| 1 | 561 | NORMAL | 30 | 100 % | 30 NORMAL |
| 2 | 451 | NORMAL | 30 | 93,3 % | 28 NORMAL, 1 ALTO, 1 CRÍTICO |
| 3 | 341 | PREVENTIVO | 48 | 100 % | 48 PREVENTIVO |
| 4 | 231 | ALTO | 30 | 96,7 % | 29 ALTO, 1 CRÍTICO |
| 5 | 57 | CRÍTICO | 30 | 100 % | 30 CRÍTICO |

| Real \ Sistema | NORMAL | PREVENTIVO | ALTO | CRÍTICO |
|---|---|---|---|---|
| NORMAL | 58 | 0 | 1 | 1 |
| PREVENTIVO | 0 | 48 | 0 | 0 |
| ALTO | 0 | 0 | 29 | 1 |
| CRÍTICO | 0 | 0 | 0 | 30 |

| Estado | Sensibilidad (recall) | Precisión |
|---|---|---|
| NORMAL | 96,7 % | 100 % |
| PREVENTIVO | 100 % | 100 % |
| ALTO | 96,7 % | 96,7 % |
| CRÍTICO | 100 % | 93,8 % |

Los tres errores son lecturas aisladas. Las ventanas del nivel 2 tienen horas aproximadas (14:11 a 14:12), por lo que parte del error pudo venir del momento en que se sacaba el agua. El estado esperado de cada nivel se asignó por el volumen real; los niveles cercanos a un umbral (25, 50 o 75) son los más sensibles.

### Detección de anomalías de la IA (inyección de saltos de tamaño conocido)

3 corridas de 240 puntos cada una, con deriva lenta y ruido gaussiano; las anomalías inyectadas fueron de 5, 8, 12, 20 y 40 puntos.

| Ruido (σ) | TP | FN | FP | TN | Exactitud | Precisión | Sensibilidad | F1 |
|---|---|---|---|---|---|---|---|---|
| 0,3 (sensor limpio) | 31 | 0 | 4 | 655 | 0,994 | 0,886 | 1,000 | 0,939 |
| 1,0 (sensor ruidoso) | 29 | 2 | 5 | 654 | 0,990 | 0,853 | 0,935 | 0,892 |

- Anomalías de 8 puntos o más: detectadas el 100 %. Anomalías de 5 puntos con sensor ruidoso: 71 %.
- Limitación: el punto de recuperación (el salto de vuelta tras una anomalía) también se marca como anomalía (21 de 30 y 22 de 30 en las dos corridas).
- Las anomalías de esta prueba se inyectaron por MQTT (datos simulados) contra el gateway real.
## Resultados funcionales

- Los 4 sensores (BME280, BH1750, HC-SR04, HX711) operan simultáneamente sobre una arquitectura multitarea FreeRTOS, sin bloqueo del servidor web.
- La lógica de fusión responde correctamente a los umbrales definidos (25/50/75%), con escalamiento climático verificado de forma aislada, tanto al vaciar como al llenar el modelo a escala del embalse.
- El tablero web refleja el estado del sistema con una latencia de actualización ≤3s, y permite silenciar la alarma y controlar la bomba de forma remota y autenticada.
- La celda de carga, tras corregir su montaje mecánico, alcanzó un error promedio de calibración de 4.04g (máximo 10.13g) sobre un rango de 90-402g — una mejora sustancial respecto al primer intento (73.8g promedio, 148g máximo).
- El sensor de nivel (HC-SR04) se calibró contra referencia física, con `SENSOR_ALTURA_CM = 10.54cm` y `NIVEL_MAX_CM = 5.44cm`.

## Análisis crítico

- **El HC-SR04 resultó más confiable que la celda de carga** en este montaje específico: la celda es sensible a interferencia mecánica externa (presión accidental, vibraciones), mientras el sensor ultrasónico se mantuvo estable. Esto llevó a rediseñar la lógica de fusión para ponderar más el nivel, en vez de mantener un promedio simple 50/50 — una decisión basada en evidencia empírica del banco de pruebas, no en una suposición de diseño inicial.
- **El diagnóstico de fallas mecánicas mediante el patrón de los datos crudos** (saltos de signo en la lectura del HX711) permitió distinguir un problema de montaje de un problema de calibración pura — una lección relevante: no toda "mala calibración" se resuelve recalculando el factor, a veces la causa raíz es física.
- **La organización de pines por zona física del ESP32** simplificó el cableado, pero también reveló una restricción no evidente al inicio: GPIO2 (usado inicialmente para el SCK del HX711) interfiere con el proceso de subida de firmware si tiene un periférico activo conectado — una lección de diseño de hardware embebido que se documentó y corrigió reubicando la señal.
- Aunque el prototipo opera a escala de laboratorio, la lógica de fusión, el modelo de evapotranspiración y la arquitectura de sensado son directamente trasladables a un sitio real como el **embalse de Tominé**, ajustando únicamente las constantes físicas (área del cuerpo de agua, altura máxima) a la escala real.

## Evidencia gráfica

| | |
|---|---|
| <img width="450" src="https://github.com/user-attachments/assets/44e013f3-1809-474c-bff4-b2282763a502" alt="Monitor Serial en estado crítico"> | <img width="450" src="https://github.com/user-attachments/assets/5b403d55-b448-42fe-9102-efb26d9a4b91" alt="Tablero web en estado normal"> |
| *Monitor Serial mostrando el sistema en estado CRÍTICO (nivel 13.7%, riesgo 93.1%), con lectura de todas las variables y estado de los 4 sensores.* | *Tablero web mostrando el sistema en estado NORMAL (nivel 100%, riesgo 6.7%), confirmando que la lógica de fusión refleja correctamente el estado en ambos medios de visualización.* |

---

<!-- JC:r144:start -->
## 14.4 Captura de 57 horas (responsable: Juan Camilo)

El ESP32 registró una fila por minuto desde el lunes 9 de noviembre (22:02) hasta el jueves 12 de noviembre (07:42): 57 h 40 min de operación continua. Se guardaron 3 424 de 3 442 filas esperadas (99,5 %), sin reinicios y con 2 huecos mayores a 90 s.

| Resultado | Valor |
|---|---|
| Peso al inicio y al final | 560,9 g y 582,1 g |
| Escalones de peso | +56,2 g (lunes 22:51) y +32,1 g (martes 21:04) |
| Evaporación estimada por el peso | 1,82 mm/día |
| Evaporación por Hargreaves-Samani (modelo) | 1,04 mm/día |
| Correlación peso vs. temperatura | r = −0,80 (−5,4 g por °C; R² = 0,85 frente a 0,67 solo con el tiempo) |
| Temperatura máxima del BME280 | 46,9 °C con 54 612 lux (sol directo sobre el sensor) |
| HC-SR04 | Distribución bimodal (4,2 a 5,5 cm) y 12 lecturas sin eco |

![Peso y escalones](1_peso_y_escalones.png)

![Variables ambientales](2_ambiente.png)

![Evaporación](3_evaporacion.png)

![Calidad de los sensores](4_calidad_sensores.png)

**Conclusión.** La balanza sirve para el nivel y para cambios grandes, pero no para medir evaporación a escala de mililitros: el ruido (±13 a 15 g) es mayor que la evaporación esperada (~15 mL por día) y el peso depende de la temperatura. Por eso la evaporación se reporta con el modelo de Hargreaves-Samani y no con la balanza. Mejora prevista: sombrear la celda y el BME280 y compensar el peso por temperatura.
<!-- JC:r144:end -->
