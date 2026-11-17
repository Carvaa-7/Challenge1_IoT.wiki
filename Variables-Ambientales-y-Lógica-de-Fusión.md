## Algoritmo de fusión

```
riesgo_nivel = 100 - nivel_pct                     (ultrasonido)
riesgo_peso  = 100 - (peso_g / 560) * 100          (celda de carga)

si |riesgo_nivel - riesgo_peso| > 20:
    riesgo_base = max(riesgo_nivel, riesgo_peso)   (conservador: el peor caso)
si no:
    riesgo_base = (riesgo_nivel + riesgo_peso) / 2

IEE = 0.4 * T_norm + 0.3 * (1 - HR_norm) + 0.3 * lux_norm   (estres ambiental)
si IEE > 0.7 y riesgo_base >= 25:
    riesgo_final = riesgo_base + 25
si no:
    riesgo_final = riesgo_base
```

Normalización: temperatura de 15 a 30 °C, humedad de 30 a 100 %, luz de 0 a 100 000 lux.

Umbrales del estado: 25 (PREVENTIVO), 50 (ALTO), 75 (CRÍTICO).

## Variables ambientales

| Variable | Sensor | Uso |
|---|---|---|
| Temperatura, humedad y presión | BME280 | Índice de estrés ambiental (IEE) y registro |
| Luz (lux) | BH1750 | Índice de estrés ambiental y estimación de evaporación |
| Nivel | HC-SR04 | Riesgo por nivel |
| Peso | Celda de carga + HX711 | Riesgo por peso |

## Por qué se fusionan dos medidas

Las dos medidas fallan de maneras distintas. El ultrasonido puede variar por ecos o inclinación de la superficie; la celda de carga se desvía con la temperatura (ver *Resultados y Análisis*, sección 14.4). Con una discrepancia mayor a 20 puntos el sistema asume el peor caso. En las pruebas con agua real (sección 14.2), los errores de los dos sensores tuvieron signos opuestos y la fusión los compensó en parte.

## Calibración y referencia del peso

Ver *Diseño de Hardware*, sección 4.5. Reiniciar el ESP32 vuelve a fijar la referencia del peso, por lo que debe hacerse con el tanque lleno y quieto.