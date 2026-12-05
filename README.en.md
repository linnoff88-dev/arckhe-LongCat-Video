# LongCat-Video

[![LongCat-Video — open long video](https://linnoff88-dev.github.io/arckhe-longcat-video/guia/)](https://linnoff88-dev.github.io/arckhe-longcat-video/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

LongCat-Video is an artificial intelligence model that creates videos, released for free by Meituan, a large Chinese tech company. You describe a scene in text, or hand it an image or the start of a video, and it generates the rest in 720p at 30 frames per second, including videos several minutes long. The Avatar version takes a photo and an audio clip and makes the person speak with synced lips. It is for people who make videos and want to run everything on their own server, without paying for credits. It needs a large NVIDIA graphics card and 80 to 160 GB of disk for the models.

## 📖 User guide

Full guide (landing + step by step): **https://linnoff88-dev.github.io/arckhe-longcat-video/guia/en/**

## In a few lines

- **13.6 billion parameters**, one model for text → video, image → video and video continuation.
- **Minutes-long video** without color drift or quality loss (trained by continuing videos).
- **720p at 30 fps**: 480p draft, LoRA refinement, block sparse attention and 16 steps instead of 50+.
- **LongCat-Video-Avatar 1.5** (May 21, 2026): photo + audio become a talking person, lip sync via Whisper-Large, 8 steps, int8 mode.
- **MIT license** for code and weights.

## Quick start

```bash
git clone https://github.com/linnoff88-dev/arckhe-longcat-video.git && cd LongCat-Video
conda create -n longcat-video python=3.10 && conda activate longcat-video
pip install torch==2.6.0+cu124 torchvision==0.21.0+cu124 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/cu124
pip install ninja psutil packaging flash_attn==2.7.4.post1
pip install -r requirements.txt
huggingface-cli download meituan-longcat/LongCat-Video --local-dir ./weights/LongCat-Video
torchrun run_demo_text_to_video.py --checkpoint_dir=./weights/LongCat-Video --enable_compile
```

## Origin

Mirror of [meituan-longcat/LongCat-Video](https://github.com/meituan-longcat/LongCat-Video) (Meituan LongCat Team, MIT license), with a guide by [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-ai/). The original README is in [README.upstream.md](README.upstream.md). Technical reports: [LongCat-Video (arXiv 2510.22200)](https://arxiv.org/abs/2510.22200) and [Avatar 1.5 (arXiv 2605.26486)](https://arxiv.org/abs/2605.26486).
