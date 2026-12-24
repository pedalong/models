# Modelos de análisis de Pedalong

Catálogo 2026.12.5 de los modelos que usan Pedalong y Pedalong Estudio para analizar audio en el propio
dispositivo. El manifiesto es `catalogo.json`: cada archivo lleva su tamaño y su huella SHA-256, que la app
comprueba antes de usarlo.

| Archivo | Para | Nivel | Tamaño | Obra original |
|---|---|---|---|---|
| `beat_mel.onnx` | pulsos | basico | 0.3 MB | beat_this (Institute of Computational Perception, JKU Linz) (MIT) |
| `beat_small0.T750.int8.onnx` | pulsos | basico | 4.6 MB | beat_this (Institute of Computational Perception, JKU Linz) (MIT) |
| `beat_small0.int8.onnx` | pulsos | basico | 4.0 MB | beat_this (Institute of Computational Perception, JKU Linz) (MIT) |
| `beat_final0.int8.onnx` | pulsos | escritorio | 22.2 MB | beat_this (Institute of Computational Perception, JKU Linz) (MIT) |
| `crema_acordes.onnx` | acordes | basico | 2.2 MB | CREMA (convolutional and recurrent estimators for music analysis) (BSD-2-Clause) |
| `basic_pitch.onnx` | acordes | basico | 0.2 MB | Basic Pitch (Spotify) (Apache-2.0) |
| `voz_umxhq.int8.onnx` | voz | basico | 9.0 MB | Open-Unmix «umxhq» (Inria) (MIT) |
| `voz_fonemas.int8.onnx` | voz | basico | 4.9 MB | LyricsAlignment-Multilingual (Queen Mary University of London) (MIT) |
| `voz_kuielab_b.onnx` | voz | basico | 29.7 MB | KUIELab-MDX-Net (CC-BY-4.0) |
| `fonemas_en.txt` | voz | basico | 2.0 MB | CMU Pronouncing Dictionary (BSD-2-Clause) |
| `fonemas_zh.txt` | voz | basico | 0.1 MB | pinyin-data y Unihan (MIT y Unicode-3.0) |

Los `.onnx` son los pesos que publican sus autores, convertidos o pasados a 8 bits cuando se indica, y los `.txt`, diccionarios de
pronunciación abreviados. Cada uno lleva la licencia de su obra original:

- **CREMA (convolutional and recurrent estimators for music analysis)**, https://github.com/bmcfee/crema. Copyright (c) 2017, Brian McFee. Licencia BSD-2-Clause. Pesos del autor, convertidos a ONNX con el espectro dentro del grafo. Brian McFee y Juan Pablo Bello, «Structured training for large-vocabulary chord recognition», ISMIR 2017.
- **beat_this (Institute of Computational Perception, JKU Linz)**, https://github.com/CPJKU/beat_this. Copyright (c) 2024 Institute of Computational Perception, JKU Linz, Austria. Licencia MIT. Pesos del autor, convertidos a ONNX (el mel, aparte).
- **Open-Unmix «umxhq» (Inria)**, https://github.com/sigsep/open-unmix-pytorch. Copyright (c) 2019 Inria (Fabian-Robert Stöter, Antoine Liutkus). Licencia MIT. La red de voz de los pesos publicados en Zenodo (3370489), convertida a ONNX y pasada a 8 bits.
- **KUIELab-MDX-Net**, https://zenodo.org/records/6513062. Minseok Kim, Woosung Choi, Jaehwa Chung, Daewon Lee y Soonyoung Jung. Licencia CC-BY-4.0. La red de voz de la variante B, sin cambios. «KUIELab-MDX-Net: A Two-Stream Neural Network for Music Demixing», 2021.
- **LyricsAlignment-Multilingual (Queen Mary University of London)**, https://github.com/jhuang448/LyricsAlignment-Multilingual. Copyright (c) 2022 Jiawen Huang. Licencia MIT. Pesos de la autora («Baseline»), convertidos a ONNX y pasados a 8 bits.
- **Basic Pitch (Spotify)**, https://github.com/spotify/basic-pitch. Copyright 2022 Spotify AB. Licencia Apache-2.0. Los pesos que publica Spotify, en su versión ONNX y sin cambios. Rachel M. Bittner y otros, «A Lightweight Instrument-Agnostic Model for Polyphonic Note Transcription and Multipitch Estimation», ICASSP 2022.
- **CMU Pronouncing Dictionary**, https://github.com/cmusphinx/cmudict. Copyright (C) 1993-2015 Carnegie Mellon University. All rights reserved.. Licencia BSD-2-Clause. Sonidos agrupados en 28 clases.
- **pinyin-data y Unihan**, https://github.com/mozillazg/pinyin-data. Copyright (c) 2016 mozillazg. Copyright © 1991-2026 Unicode, Inc.. Licencia MIT y Unicode-3.0. La lectura más común de cada carácter (kMandarin), con los sonidos agrupados en 28 clases.

Los textos completos de las licencias están en `licencias/`.
