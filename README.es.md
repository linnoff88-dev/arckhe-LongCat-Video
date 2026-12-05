# LongCat-Video

[![LongCat-Video — video largo abierto](https://linnoff88-dev.github.io/arckhe-longcat-video/guia/)](https://linnoff88-dev.github.io/arckhe-longcat-video/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

LongCat-Video es un modelo de inteligencia artificial que crea videos, publicado gratis por Meituan, una gran empresa tecnológica china. Describes una escena en texto, o le das una imagen o el comienzo de un video, y genera la continuación en 720p a 30 cuadros por segundo, incluso videos de varios minutos. La versión Avatar recibe una foto y un audio y hace hablar a la persona con los labios sincronizados. Sirve para quien produce video y quiere ejecutar todo en su propio servidor, sin pagar por créditos. Necesita una tarjeta de video NVIDIA grande y de 80 a 160 GB de disco para los modelos.

## 📖 Guía de uso

Guía completa (landing + paso a paso): **https://linnoff88-dev.github.io/arckhe-longcat-video/guia/es/**

## En pocas líneas

- **13,6 mil millones de parámetros**, un solo modelo para texto → video, imagen → video y continuación de video.
- **Video de minutos** sin perder color ni calidad (entrenado continuando videos).
- **720p a 30 fps**: borrador en 480p, refinamiento con LoRA, atención dispersa por bloques y 16 pasos en lugar de más de 50.
- **LongCat-Video-Avatar 1.5** (21/05/2026): foto + audio se convierten en una persona hablando, sincronía labial con Whisper-Large, 8 pasos, modo int8.
- **Licencia MIT** en el código y en los pesos.

## Inicio rápido

```bash
git clone https://github.com/linnoff88-dev/arckhe-longcat-video.git && cd LongCat-Video
conda create -n longcat-video python=3.10 && conda activate longcat-video
pip install torch==2.6.0+cu124 torchvision==0.21.0+cu124 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/cu124
pip install ninja psutil packaging flash_attn==2.7.4.post1
pip install -r requirements.txt
huggingface-cli download meituan-longcat/LongCat-Video --local-dir ./weights/LongCat-Video
torchrun run_demo_text_to_video.py --checkpoint_dir=./weights/LongCat-Video --enable_compile
```

## Origen

Espejo de [meituan-longcat/LongCat-Video](https://github.com/meituan-longcat/LongCat-Video) (Meituan LongCat Team, licencia MIT), con guía de [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-ai/). El README original está en [README.upstream.md](README.upstream.md). Informes técnicos: [LongCat-Video (arXiv 2510.22200)](https://arxiv.org/abs/2510.22200) y [Avatar 1.5 (arXiv 2605.26486)](https://arxiv.org/abs/2605.26486).
