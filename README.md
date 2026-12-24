# Modelos de análisis de Pedalong

Catálogo 2026.12.2 de los modelos que usan Pedalong y Pedalong Estudio para analizar audio en el propio
dispositivo. El manifiesto es `catalogo.json`: cada archivo lleva su tamaño y su huella SHA-256, que la app
comprueba antes de usarlo.

| Archivo | Para | Nivel | Tamaño | Obra original |
|---|---|---|---|---|
| `beat_mel.onnx` | pulsos | basico | 0.3 MB | beat_this (Institute of Computational Perception, JKU Linz) (MIT) |
| `beat_small0.T750.int8.onnx` | pulsos | basico | 4.6 MB | beat_this (Institute of Computational Perception, JKU Linz) (MIT) |
| `beat_small0.int8.onnx` | pulsos | basico | 4.0 MB | beat_this (Institute of Computational Perception, JKU Linz) (MIT) |
| `beat_final0.int8.onnx` | pulsos | escritorio | 22.2 MB | beat_this (Institute of Computational Perception, JKU Linz) (MIT) |
| `crema_acordes.onnx` | acordes | basico | 2.2 MB | CREMA (convolutional and recurrent estimators for music analysis) (BSD-2-Clause) |

Son conversiones a ONNX (y cuantizaciones) de los pesos publicados por sus autores, cada una con la licencia de su obra original:

- **CREMA (convolutional and recurrent estimators for music analysis)**, https://github.com/bmcfee/crema. Copyright (c) 2017, Brian McFee. Licencia BSD-2-Clause.
- **beat_this (Institute of Computational Perception, JKU Linz)**, https://github.com/CPJKU/beat_this. Copyright (c) 2024 Institute of Computational Perception, JKU Linz, Austria. Licencia MIT.

Los textos completos de las licencias están en `licencias/`.
