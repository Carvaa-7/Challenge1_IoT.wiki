# Implementación Física y Carcasa

## Diseño por zonas funcionales

La carcasa se diseñó en **SolidWorks** (modelado por un colaborador externo del equipo según especificación técnica detallada) y se fabricó por **impresión 3D**, organizada en 5 zonas funcionales para lograr una presentación profesional y ordenada — respondiendo directamente a retroalimentación del Challenge #1 sobre desorganización del cableado.

| Zona | Contenido | Consideración de diseño |
|---|---|---|
| 1 — Ventana de luz | BH1750 | Orientada hacia el cielo, sin obstrucciones |
| 2 — Rejilla de ventilación (radiation shield) | BME280 | Louvers para permitir circulación de aire sin exposición directa al sol |
| 3 — Panel frontal | LCD, buzzer, 4 LEDs | Sin botones físicos (navegación por ciclo automático + control remoto vía web) |
| 4 — Compartimento sellado principal | ESP32, módulo relé, perfboard de conexiones | Tapa trasera removible para mantenimiento |
| 5 — Compartimento del HX711 | HX711, junto a la celda de carga | Separado del compartimento principal para minimizar la longitud del cable analógico entre la celda y el amplificador (reduce ruido) |

## Sistema tanque / celda de carga (modelo a escala del embalse de Tominé)

- Tanque de 14cm de diámetro × 8cm de alto, usado como **modelo a escala de laboratorio** para emular el comportamiento de un cuerpo de agua como el embalse de Tominé, con tope operativo de llenado al 80% (~6.5cm) para no exceder la capacidad segura de la celda de carga de 1kg.
- **Montaje mecánico de la celda:** un extremo fijo atornillado a una base rígida, el otro extremo sostiene una plataforma móvil donde se apoya el tanque — con 3-5mm de holgura para que la celda flexione libremente sin rozar otras piezas.
- El sensor HC-SR04 está anclado a la estructura fija (no a la plataforma móvil), a una altura de 10-11cm sobre la base.
- La manguera de recirculación de la bomba se dejó con holgura suficiente para no transmitir tensión mecánica a la plataforma de la celda de carga (evitando contaminar la medición de peso).

## Circuito hidráulico

- Bomba sumergible DC (modelo SIG0833), ubicada dentro del tanque.
- Una sola manguera de recirculación (no se requiere manguera de succión al ser bomba sumergible).
- Se descartó el uso de un sensor de flujo (YF-S201) por no ser una variable exigida en la rúbrica del Challenge #2, priorizando el tiempo disponible.

## Nivel de madurez del prototipo

- Integración completa de todos los módulos dentro de la carcasa (sensores, control, alimentación).
- Cableado organizado por zona física de la placa ESP32 (ver [[Diseño de Hardware]]).
- Fuente de alimentación externa dedicada para la bomba (según voltaje nominal del motor).
- Pendiente/a mejorar como trabajo futuro: fijación permanente de conectores (actualmente en protoboard/perfboard) mediante PCB dedicado, y escalamiento del modelo a un sitio real como el embalse de Tominé — ver [[Conclusiones, Retos y Trabajo Futuro]].

## Fotos y evidencia

<img src="URL_DE_TU_FOTO_1" width="500" alt="Carcasa del prototipo HydroSentry ensamblada">
<img width="4160" height="3120" alt="Foto 3" src="https://github.com/user-attachments/assets/f00e9107-57dc-45cc-8181-1982d88dacba" />

*Vista general de la carcasa impresa en 3D con el prototipo ensamblado.*

<img src="URL_DE_TU_FOTO_2" width="500" alt="Montaje de la celda de carga y el tanque">

*Montaje del sistema tanque/celda de carga, mostrando la plataforma móvil y la holgura de montaje.*

<img src="<img width="4160" height="3120" alt="Foto 3" src="https://github.com/user-attachments/assets/f00e9107-57dc-45cc-8181-1982d88dacba" />" width="500" alt="Cableado interno organizado por zonas">

*Cableado interno organizado por zona física del ESP32 (sensores a la izquierda, LEDs/LCD a la derecha).*