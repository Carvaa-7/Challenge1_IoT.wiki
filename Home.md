# HydroSentry Challenge
### Sistema IoT para monitoreo y alerta temprana de riesgo hídrico en un tanque o en un espacio almacenador de agua.

**Challenge #2 — Internet de las Cosas**  
Facultad de Ingeniería — Universidad de La Sabana  
2026-2

---

## Equipo

| Integrante | Rol |
|---|---|
| David Carvajal | Documentación y parte de implementación física |
| Sofy Prada | Parte de documentación y parte de implementación física |
| Juan Camilo Estevez | Implementación física |

---

## Resumen

HydroSentry es un prototipo IoT de bajo costo diseñado para
monitorear variables asociadas a la disponibilidad y riesgo
hídrico en puntos de almacenamiento de agua.

El sistema utiliza un ESP32 como unidad de procesamiento y
combina variables hidráulicas y ambientales (nivel de agua, peso del tanque, 
temperatura/humedad ambiente y luz solar) para estimar un
nivel de riesgo hídrico y generar alertas locales.

La solución integra sensores, procesamiento de datos,
visualización en tiempo real, alarmas y un actuador hidráulico,
permitiendo pasar de la medición a la toma de decisiones
automática.

Este cuenta con un sistema para informar este riesgo mencionado mediante:
- El semáforo de 4 LEDs físico, con tal de poder 
observar el tipo de riesgo mediante el color que este prendido.
- Un LCD con ciclo automático de pantallas (si cambia nivel cambia también 
automáticamente este en el LCD)
- Un buzzer no bloqueante para que no se detenga ni se congele la ejecución del resto del código
- Un tablero web embebido, que ofrece un medio de visualización 

Además, Se controla de manera remota la activación o detención de la circulación de agua desde el tablero web


---

##  Objetivo

Desarrollar un sistema IoT capaz de monitorear desde un tablero web embebido y desde un LCD, las condiciones
de disponibilidad de agua y detectar tempranamente situaciones
de riesgo hídrico mediante la integración de múltiples
variables ambientales.

---


## Motivación

Tominé, Cundinamarca, presenta variabilidad climática (temporadas secas marcadas, alta radiación solar en ciertas épocas) que puede acelerar la pérdida de agua por evaporación en tanques de almacenamiento comunitarios o agrícolas sin que esto sea evidente a simple vista. HydroSentry busca anticipar ese riesgo combinando la medición directa (nivel, peso) con un modelo predictivo del estrés evaporativo, en vez de solo alertar cuando el nivel ya es crítico.

## Problema

La disponibilidad de agua puede verse afectada por factores
como la disminución del nivel almacenado y condiciones
ambientales que favorecen una mayor evaporación.

El reto plantea la necesidad de integrar variables hidráulicas
y meteorológicas para detectar condiciones de riesgo de manera
oportuna.

---

##  Solución propuesta

HydroSentry integra:

- 💧 Nivel del agua
- ⚖️ Peso del tanque
- 🌡️ Temperatura
- 💦 Humedad relativa
- ☀️ Radiación solar estimada
- 🌬️ Presión atmosférica

Estas variables son procesadas por el ESP32 mediante una lógica
de fusión para determinar un nivel de riesgo.

El resultado se comunica localmente mediante:

- LCD
- LEDs indicadores
- Buzzer
- Control de bomba mediante relé

---

##  Tecnologías

- ESP32
- HC-SR04
- HX711 + celda de carga
- DHT22
- LDR
- BMP180
- LCD
- LEDs
- Buzzer
- Relé
- Bomba de agua
- Wokwi

---

##  Estados del sistema

| Indicador | Estado |
|---|---|
| 🟢 Verde | Normal |
| 🟡 Amarillo | Preventivo |
| 🟠 Naranja | Alto |
| 🔴 Rojo | Crítico |

Cuando el sistema alcanza una condición de alerta alta o crítica,
el LCD cambia automáticamente a la pantalla de riesgo y se
activa la alarma sonora.

---

##  Validación

La solución fue desarrollada y validada inicialmente mediante
simulación, verificando el comportamiento de sensores,
procesamiento, visualización, alarmas y actuación de la bomba.

Posteriormente se implementará y validará el prototipo físico.

---

##  Documentación

- [Contexto y problema]
- [Requisitos y restricciones]
- [Solución propuesta]
- [Arquitectura]
- [Diseño de hardware]
- [Diseño de software]
- [Implementación]
- [Pruebas y validación]
- [Resultados]
- [Conclusiones]
- [Referencias]
- [Anexos]