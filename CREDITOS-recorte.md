# Modelos partidos en trozos

Copias sin cambios de dos modelos públicos, partidas en trozos de menos de 100 MB para poder descargarlas con `git clone`. Cada modelo está en su rama.

| Rama | Modelo | Autores | Licencia |
|---|---|---|---|
| `voz` | Parakeet TDT 0.6B v3 (ONNX int8), transcripción | [NVIDIA](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3); conversión a ONNX int8 de [sherpa-onnx (k2-fsa)](https://github.com/k2-fsa/sherpa-onnx) | [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `recorte` | IS-Net general use (ONNX), recorte de fondo | [DIS, Xuebin Qin y colaboradores](https://github.com/xuebinqin/DIS); archivo ONNX distribuido por [rembg](https://github.com/danielgatis/rembg) | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |

Para recomponer un archivo: `cat encoder.int8.onnx.parte-* > encoder.int8.onnx` y comprobarlo con `SUMAS-voz.txt` (SHA-256).
