# Variables Ambientales y Lógica de Fusión

## Variables medidas

| Variable | Sensor | Rol en el sistema |
|---|---|---|
| Nivel de agua (cm, %) | HC-SR04 | Variable principal de riesgo — la más confiable en este montaje |
| Peso del tanque (g) | HX711 + celda de carga | Variable redundante de riesgo, contrasta contra el nivel |
| Temperatura (°C) | BME280 | Entrada del Índice de Estrés Evaporativo (IEE) y de Hargreaves-Samani |
| Humedad relativa (%) | BME280 | Entrada del IEE |
| Presión atmosférica (hPa) | BME280 | Informativa / contexto ambiental |
| Luz / radiación (lx) | BH1750 | Entrada del IEE (proxy de radiación solar) |

Cabe aclarar que el BME280 y el BH1750 miden **condiciones del ambiente que rodea el tanque**, no del agua en sí — alimentan el modelo de estrés evaporativo, no una medición directa del volumen.

## Lógica de fusión (riesgo base)

Se calcula un riesgo por nivel y un riesgo por peso, cada uno normalizado a 0-100% (100% = tanque vacío):