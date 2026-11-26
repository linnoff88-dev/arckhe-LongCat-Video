ï»¿# LongCat-Video

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![LongCat-Video ê¢â¬â vêÂ­deo longo aberto](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O LongCat-Video êÂ© um modelo de inteligêÂªncia artificial que cria vêÂ­deos, publicado de graêÂ§a pela Meituan, uma grande empresa chinesa de tecnologia. VocêÂª descreve uma cena em texto, ou entrega uma imagem ou o comeêÂ§o de um vêÂ­deo, e ele gera a continuaêÂ§êÂ£o em 720p a 30 quadros por segundo, inclusive vêÂ­deos de vêÂ¡rios minutos. A versêÂ£o Avatar recebe uma foto e um êÂ¡udio e faz a pessoa falar com a boca sincronizada. Serve para quem produz vêÂ­deo e quer rodar tudo no prêÂ³prio servidor, sem pagar por crêÂ©dito. Precisa de uma placa de vêÂ­deo NVIDIA grande e de 80 a 160 GB de disco para os modelos.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

## Em poucas linhas

- **13,6 bilhêÂµes de parêÂ¢metros**, um modelo sêÂ³ para texto ê¢â â vêÂ­deo, imagem ê¢â â vêÂ­deo e continuaêÂ§êÂ£o de vêÂ­deo.
- **VêÂ­deo de minutos** sem perder cor nem qualidade (treinado continuando vêÂ­deos).
- **720p a 30 fps**: rascunho em 480p, refinamento por LoRA, atenêÂ§êÂ£o esparsa por blocos e 16 passos em vez de 50+.
- **LongCat-Video-Avatar 1.5** (21/05/2026): foto + êÂ¡udio viram pessoa falando, sincronia pelo Whisper-Large, 8 passos, modo int8.
- **LicenêÂ§a MIT** no cêÂ³digo e nos pesos.

## InêÂ­cio rêÂ¡pido

```bash
git clone https://github.com/linnoff88-dev/LongCat-Video.git && cd LongCat-Video
conda create -n longcat-video python=3.10 && conda activate longcat-video
pip install torch==2.6.0+cu124 torchvision==0.21.0+cu124 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/cu124
pip install ninja psutil packaging flash_attn==2.7.4.post1
pip install -r requirements.txt
huggingface-cli download meituan-longcat/LongCat-Video --local-dir ./weights/LongCat-Video
torchrun run_demo_text_to_video.py --checkpoint_dir=./weights/LongCat-Video --enable_compile
```

## Origem

Espelho de [meituan-longcat/LongCat-Video](https://github.com/meituan-longcat/LongCat-Video) (Meituan LongCat Team, licenêÂ§a MIT), com guia do [ARCKHÉ AI](https://ARCKHÉ AI). O README original estêÂ¡ em [README.upstream.md](README.upstream.md). RelatêÂ³rios têÂ©cnicos: [LongCat-Video (arXiv 2510.22200)](https://arxiv.org/abs/2510.22200) e [Avatar 1.5 (arXiv 2605.26486)](https://arxiv.org/abs/2605.26486).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>