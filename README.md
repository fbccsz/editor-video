<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/MoviePy-1.0.3-00B140?style=for-the-badge&logo=python&logoColor=white" alt="MoviePy">
  <img src="https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge" alt="Status">
</p>

<h1 align="center">🎬 Frameflow</h1>

<p align="center">
  <strong>Crie vídeos a partir de imagens e locução — no terminal ou direto no navegador.</strong><br>
  <em>Create videos from images and narration — via CLI or directly in the browser.</em>
</p>

<p align="center">
  <a href="https://fbccsz.github.io/editor-video/"><strong>🌐 Live Demo</strong></a> ·
  <a href="#-instalação--installation"><strong>📦 Instalação</strong></a> ·
  <a href="#-arquitetura--architecture"><strong>🏗️ Arquitetura</strong></a>
</p>

---

## 📖 Sobre / About

**🇧🇷 Português:**
O Frameflow transforma uma sequência de imagens e uma locução em vídeo profissional. O projeto oferece duas formas de criar: uma ferramenta Python de linha de comando para exportação em MP4 (H.264 + AAC) com controle total de resolução, FPS e compressão, e uma demonstração web que processa tudo localmente no navegador sem enviar nenhum arquivo para servidores.

**🇺🇸 English:**
Frameflow turns a sequence of images and a narration track into a polished video. The project provides two creation paths: a Python CLI tool that exports MP4 (H.264 + AAC) with full control over resolution, FPS, and compression, and a web demo that processes everything locally in the browser without uploading any files to a server.

---

## ✨ Features / Funcionalidades

| Feature | Python CLI | Web Demo |
|---|:---:|:---:|
| Importação de imagens (PNG, JPG, WEBP) | ✅ | ✅ |
| Trilha sonora / narração | ✅ | ✅ |
| Resolução customizável | ✅ | ✅ |
| Controle de FPS | ✅ | — |
| Preset de codificação H.264 | ✅ | — |
| Controle de CRF (qualidade) | ✅ | — |
| Formatos 16:9, 9:16, 1:1 | ✅ | ✅ |
| Qualidade Alta (1080p) / Rápida (720p) | — | ✅ |
| Exportação MP4 | ✅ | — |
| Exportação WebM | — | ✅ |
| Processamento 100% local | ✅ | ✅ |
| Correção automática de orientação EXIF | ✅ | — |
| Prévia em tempo real | — | ✅ |
| Download direto no navegador | — | ✅ |

---

## 🛠️ Tech Stack

| Componente | Tecnologia |
|---|---|
| **Backend / CLI** | Python 3.10+, MoviePy, Pillow, NumPy |
| **Codificação de vídeo** | FFmpeg (H.264 + AAC) |
| **Frontend Web** | HTML5, CSS3, JavaScript (ES2022) |
| **APIs do navegador** | MediaRecorder, Canvas, Web Audio API |
| **Deploy** | GitHub Pages (GitHub Actions) |

---

## 📦 Instalação / Installation

### Versão Python / Python Version

**Pré-requisitos:** Python 3.10+ e [FFmpeg](https://ffmpeg.org/download.html) instalado no sistema.

```bash
# Clone o repositório / Clone the repository
git clone https://github.com/fbccsz/editor-video.git
cd editor-video

# Crie e ative o ambiente virtual / Create and activate virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Instale as dependências / Install dependencies
pip install -r requirements.txt
```

### Demo Web / Web Demo

Nenhuma instalação necessária. Acesse diretamente:

**🌐 https://fbccsz.github.io/editor-video/**

Ou abra localmente:

```bash
# Sirva a pasta web com qualquer servidor HTTP
cd web
python -m http.server 8000
# Acesse http://localhost:8000
```

---

## 🚀 Uso / Usage

### Linha de Comando (Python)

**Uso básico:**

```bash
python criador_video.py --imagens ./imagens --audio locucao.mp3
```

**Uso avançado com todas as opções:**

```bash
python criador_video.py \
  --imagens ./imagens \
  --audio locucao.mp3 \
  --saida ./dist/video.mp4 \
  --largura 1920 \
  --altura 1080 \
  --fps 24 \
  --preset fast \
  --crf 18
```

**Parâmetros disponíveis / Available parameters:**

| Parâmetro | Padrão | Descrição |
|---|---|---|
| `--imagens` | `imagens` | Pasta com as imagens de entrada |
| `--audio` | `locucao.mp3` | Arquivo de áudio/locução |
| `--saida` | `video_pronto.mp4` | Caminho do vídeo final |
| `--largura` | `1920` | Largura em pixels |
| `--altura` | `1080` | Altura em pixels |
| `--fps` | `24` | Quadros por segundo |
| `--preset` | `fast` | Velocidade H.264 (`ultrafast` a `slow`) |
| `--crf` | `18` | Qualidade H.264 (0–51, menor = melhor) |

> As imagens suportadas (PNG, JPG, JPEG, WEBP) são ordenadas pelo nome, dividindo igualmente a duração do áudio entre elas. Cada imagem é recortada ao centro para preencher a resolução escolhida.

### Demo Web

1. Acesse **https://fbccsz.github.io/editor-video/**
2. Selecione suas imagens (PNG, JPG ou WEBP)
3. Opcionalmente, adicione uma trilha sonora (MP3, WAV, OGG ou M4A)
4. Ajuste o formato (16:9, 9:16 ou 1:1) e a qualidade
5. Clique em **Gerar meu vídeo**
6. Assista à prévia e baixe o arquivo WebM

> ⚡ Todo o processamento acontece localmente no navegador. Nenhum dado é enviado para servidores.

---

## 🏗️ Arquitetura / Architecture

```
editor-video/
├── criador_video.py          # 🐍 Ferramenta CLI Python (MoviePy + FFmpeg)
├── requirements.txt           # 📋 Dependências Python
├── web/
│   ├── index.html             # 🌐 Interface do editor web
│   ├── app.js                 # ⚡ Lógica de renderização (MediaRecorder API)
│   └── styles.css             # 🎨 Design dark-mode moderno
├── .github/
│   └── workflows/
│       └── deploy-pages.yml   # 🚀 Deploy automático no GitHub Pages
├── LICENSE                    # 📄 Licença MIT
└── README.md                  # 📖 Documentação
```

### Fluxo de processamento

**Python CLI:**
```
Imagens → Pillow (resize/crop) → MoviePy (timeline) → FFmpeg (H.264+AAC) → MP4
```

**Web Demo:**
```
Imagens → Canvas API (resize/crop) → MediaRecorder (VP9+Opus) → WebM
```

---

## 🚢 Deploy

O workflow em `.github/workflows/deploy-pages.yml` publica automaticamente a pasta `web/` no GitHub Pages a cada push na branch `main`.

**Para habilitar:** Acesse **Settings → Pages → Source: GitHub Actions** no repositório.

---

## 📄 Licença / License

Este projeto está licenciado sob a **MIT License**. Veja o arquivo [LICENSE](./LICENSE) para mais detalhes.

This project is licensed under the **MIT License**. See the [LICENSE](./LICENSE) file for details.

---

<p align="center">
  Mantido por <strong>ysh</strong> ·
  <a href="https://www.yshdev.me/">Portfólio</a> ·
  <a href="mailto:yshdev@outlook.com">Contato</a>
</p>
