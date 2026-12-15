# Modelos de análisis de Pedalong

Catálogo 2026.12.1 de los modelos que usan Pedalong y Pedalong Estudio para analizar audio en el propio
dispositivo. El manifiesto es `catalogo.json`: cada archivo lleva su tamaño y su huella SHA-256, que la app
comprueba antes de usarlo.

| Archivo | Para | Nivel | Tamaño | Obra original |
|---|---|---|---|---|
| `beat_mel.onnx` | pulsos | basico | 0.3 MB | beat_this (Institute of Computational Perception, JKU Linz) (MIT) |
| `beat_small0.T750.int8.onnx` | pulsos | basico | 4.6 MB | beat_this (Institute of Computational Perception, JKU Linz) (MIT) |
| `beat_small0.int8.onnx` | pulsos | basico | 4.0 MB | beat_this (Institute of Computational Perception, JKU Linz) (MIT) |
| `beat_final0.int8.onnx` | pulsos | escritorio | 22.2 MB | beat_this (Institute of Computational Perception, JKU Linz) (MIT) |
| `btc_large_cqt.int8.onnx` | acordes | basico | 5.7 MB | BTC-ISMIR19 (Bi-directional Transformer for Chord recognition) (MIT) |
| `btc_feat_only.fp32.onnx` | secciones | basico | 0.8 MB | BTC-ISMIR19 (Bi-directional Transformer for Chord recognition) (MIT) |

Son conversiones a ONNX (y cuantizaciones) de los pesos publicados por sus autores, con licencia MIT:

- **BTC-ISMIR19 (Bi-directional Transformer for Chord recognition)**, https://github.com/jayg996/BTC-ISMIR19. Copyright (c) 2019 Jonggwon Park.
- **beat_this (Institute of Computational Perception, JKU Linz)**, https://github.com/CPJKU/beat_this. Copyright (c) 2024 Institute of Computational Perception, JKU Linz, Austria.

Los textos completos de las licencias están en `licencias/`.
