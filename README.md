# LongCat-Video

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![LongCat-Video â€” vÃ­deo longo aberto](guia/assets/banner.jpg)](https://inematds.github.io/LongCat-Video/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

O LongCat-Video Ã© um modelo de inteligÃªncia artificial que cria vÃ­deos, publicado de graÃ§a pela Meituan, uma grande empresa chinesa de tecnologia. VocÃª descreve uma cena em texto, ou entrega uma imagem ou o comeÃ§o de um vÃ­deo, e ele gera a continuaÃ§Ã£o em 720p a 30 quadros por segundo, inclusive vÃ­deos de vÃ¡rios minutos. A versÃ£o Avatar recebe uma foto e um Ã¡udio e faz a pessoa falar com a boca sincronizada. Serve para quem produz vÃ­deo e quer rodar tudo no prÃ³prio servidor, sem pagar por crÃ©dito. Precisa de uma placa de vÃ­deo NVIDIA grande e de 80 a 160 GB de disco para os modelos.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/LongCat-Video/guia/**

## Em poucas linhas

- **13,6 bilhÃµes de parÃ¢metros**, um modelo sÃ³ para texto â†’ vÃ­deo, imagem â†’ vÃ­deo e continuaÃ§Ã£o de vÃ­deo.
- **VÃ­deo de minutos** sem perder cor nem qualidade (treinado continuando vÃ­deos).
- **720p a 30 fps**: rascunho em 480p, refinamento por LoRA, atenÃ§Ã£o esparsa por blocos e 16 passos em vez de 50+.
- **LongCat-Video-Avatar 1.5** (21/05/2026): foto + Ã¡udio viram pessoa falando, sincronia pelo Whisper-Large, 8 passos, modo int8.
- **LicenÃ§a MIT** no cÃ³digo e nos pesos.

## InÃ­cio rÃ¡pido

```bash
git clone https://github.com/inematds/LongCat-Video.git && cd LongCat-Video
conda create -n longcat-video python=3.10 && conda activate longcat-video
pip install torch==2.6.0+cu124 torchvision==0.21.0+cu124 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/cu124
pip install ninja psutil packaging flash_attn==2.7.4.post1
pip install -r requirements.txt
huggingface-cli download meituan-longcat/LongCat-Video --local-dir ./weights/LongCat-Video
torchrun run_demo_text_to_video.py --checkpoint_dir=./weights/LongCat-Video --enable_compile
```

## Origem

Espelho de [meituan-longcat/LongCat-Video](https://github.com/meituan-longcat/LongCat-Video) (Meituan LongCat Team, licenÃ§a MIT), com guia do [INEMA.CLUB](https://inema.club). O README original estÃ¡ em [README.upstream.md](README.upstream.md). RelatÃ³rios tÃ©cnicos: [LongCat-Video (arXiv 2510.22200)](https://arxiv.org/abs/2510.22200) e [Avatar 1.5 (arXiv 2605.26486)](https://arxiv.org/abs/2605.26486).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>