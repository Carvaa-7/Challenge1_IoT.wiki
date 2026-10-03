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

## Navegación rápida

- ¿Por qué este problema y este sitio? → [[Contexto y Problema]]
- ¿Qué exige el reto y qué restricciones tuvimos? → [[Requisitos y Restricciones]]
- ¿Cómo está diseñado el sistema? → [[Arquitectura de la Solución]] · [[Diseño de Hardware]] · [[Diagramas UML]]
- ¿Cómo se calcula el riesgo? → [[Variables Ambientales y Lógica de Fusión]]
- ¿Cómo se visualiza y controla remotamente? → [[Servidor Web Embebido]]
- ¿Cómo se validó? → [[Banco de Pruebas]] · [[Autoevaluación del Protocolo]]
- ¿Qué se corrigió del Challenge #1? → [[Mejoras respecto al Challenge 1]]
- Resultados, conclusiones y referencias → [[Resultados y Análisis]] · [[Conclusiones, Retos y Trabajo Futuro]] · [[Referencias]]
- Código fuente y material adicional → [[Anexos]]
