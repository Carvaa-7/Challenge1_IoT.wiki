# Anexos

## Código fuente

El código fuente completo y documentado se encuentra en el repositorio de GitHub, en la carpeta `/firmware` (o la ruta correspondiente):

| Archivo | Descripción |
|---|---|
| `03_firmware_completo_hydrosentry.ino` | **Firmware final**: sensores (FreeRTOS), fusión, evapotranspiración, servidor web, alarma y LCD |
| `04_calibracion_galga.ino` | Herramienta de calibración de la celda de carga (regresión lineal) |
| `05_calibracion_hcsr04.ino` | Herramienta de calibración/verificación del sensor de nivel |
| `06_prueba_rele.ino` | Herramienta de diagnóstico del módulo relé y verificación de sensores |
| `01_sensores_freertos.ino`, `02_logica_fusion.ino`, `02b_sensores_y_fusion_integrado.ino` | Módulos de desarrollo incremental (historial de construcción del firmware) |

## Esquemáticos

_(Adjuntar aquí imágenes de los esquemáticos de cada subsistema: alimentación, sensores I2C, HC-SR04 con divisor de voltaje, HX711, LCD paralelo, driver del buzzer, módulo relé.)_

## Especificación de la carcasa

- `Especificacion_Carcasa_HydroSentry_SolidWorks.md` / `.pdf` — especificación técnica entregada para el modelado 3D (dimensiones exactas de cada componente, 5 zonas funcionales, mecánica de montaje de la celda de carga y el sistema tanque).

## Material fotográfico y de video

- Fotos del prototipo ensamblado (carcasa completa, cada zona funcional, sistema tanque/celda de carga).
- Video de demostración funcional (máx. 10 min) — enlace en [[Home]].

## Datos crudos de calibración

Ver tablas completas en [[Banco de Pruebas]].

## Transcripción del uso de IA

Ver [[Uso de Inteligencia Artificial]].