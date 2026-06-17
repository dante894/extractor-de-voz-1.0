# Quitar sonido ambiente de un video (deja solo la voz)

Usa IA (modelo [Demucs](https://github.com/facebookresearch/demucs), de
Meta/FAIR) para separar la voz del resto del audio — música, ruido de fondo,
ambiente — y genera un video nuevo con solo la voz.

## Cómo funciona

1. Extrae el audio del video con `ffmpeg`.
2. Pasa ese audio por Demucs en modo `--two-stems vocals`, que separa todo
   en dos pistas: `vocals` (voz) y `no_vocals` (todo lo demás).
3. Combina el video original con la nueva pista de voz limpia.

## Requisitos

- **Python 3.9+**
- **ffmpeg** instalado y en el PATH
- Conexión a internet **la primera vez** que lo uses (Demucs descarga el
  modelo entrenado, ~80MB, y lo guarda en caché local para usos futuros)

## Instalación

```bash
pip install -r requirements.txt
```

⚠️ Esto instala PyTorch como dependencia de Demucs — puede tardar varios
minutos y ocupar ~1-2GB de espacio en disco la primera vez.

### GPU (opcional, recomendado si tenés una NVIDIA)

Si tenés GPU NVIDIA con CUDA, Demucs la va a usar automáticamente y el
proceso va a ser mucho más rápido. Sin GPU, corre en CPU igual, solo que
más lento (puede tardar más que la duración real del video).

## Uso

```bash
python remove_ambient.py mi_video.mp4
```

Esto genera `mi_video_voz.mp4` en la misma carpeta.

### Opciones

```bash
# Elegir nombre/ruta de salida
python remove_ambient.py mi_video.mp4 -o resultado.mp4

# Usar el modelo de mayor calidad (más lento, ~4x más tiempo)
python remove_ambient.py mi_video.mp4 --model htdemucs_ft

# Forzar CPU o GPU explícitamente
python remove_ambient.py mi_video.mp4 --device cpu
python remove_ambient.py mi_video.mp4 --device cuda

# Conservar también los archivos de audio separados (vocals.wav / no_vocals.wav)
python remove_ambient.py mi_video.mp4 --keep-stems
```

## Limitaciones a tener en cuenta

- La separación de IA **no es perfecta**: en grabaciones con mucho ruido
  superpuesto a la voz, puede quedar algo de "fantasma" del ambiente, o la
  voz puede sonar levemente artificial/metálica en partes difíciles.
- Funciona mejor cuando hay una voz claramente distinguible (habla, canto)
  separada de música/ruido, que con sonidos muy mezclados o voces susurradas
  muy bajas.
- El procesamiento en CPU puede ser lento para videos largos. Para videos de
  más de 10-15 minutos, considerá cortar el video en partes o usar GPU.
