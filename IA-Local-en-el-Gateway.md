## IA local en el gateway (clásica, sin servicios externos)

Ventana de las últimas 30 lecturas de nivel.

1. **Tendencia:** regresión lineal sobre la ventana. Entrega la pendiente (puntos por minuto) y una estimación de los minutos hasta llegar a nivel crítico.
2. **Detección de anomalías:** una lectura se marca como anomalía si cumple alguna de estas condiciones:
   - z-score robusto (mediana y desviación absoluta mediana, MAD) mayor a 3,5, o
   - salto de nivel mayor a 8 puntos porcentuales entre lecturas consecutivas.

Cada análisis se guarda en la tabla `analisis` y se publica en `hydrosentry/gateway/analisis`.

## Recomendación con un modelo de lenguaje (opcional)

El gateway puede pedir una recomendación en texto a un modelo de lenguaje si se define una clave de API, con un máximo de una consulta cada 2 minutos. En las pruebas de este challenge no se usó; queda como extensión.

## Resultados y límites

Ver *Resultados y Análisis*, sección 14.2. Resumen: con un sensor limpio (σ = 0,3) la sensibilidad fue 1,0 y el F1 0,939; con un sensor ruidoso (σ = 1,0), F1 0,892. Los cambios de 8 puntos o más se detectaron siempre. Limitación: el salto de vuelta después de una anomalía también se marca como anomalía.