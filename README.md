# 🎬 Niku Studio — Next-Gen AI Video Editor & Production Suite

[![Version](https://img.shields.io/badge/version-2.5.0--AI-blue.svg)](https://github.com/nikustudio/editor)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)](https://github.com/nikustudio/editor/actions)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg)](https://nikustudio.com/download)

**Niku Studio** is an all-in-one, high-performance video editing suite powered by state-of-the-art Generative AI and automated video creation technology. Seamlessly blending traditional multi-track timeline editing with generative media workflows (similar to Filmora, InVideo, and Runway), Niku Studio empowers content creators, marketers, educators, and filmmakers to create stunning cinema-quality video in a fraction of the time.

---

## 🌟 Key Highlights & AI Innovation

* **Text-to-Video Engine 2.0:** Generate HD/4K video scenes directly from text prompts, script outlines, or blog URLs using optimized diffusion models.
* **AI Copilot & Script-to-Scene Generation:** Auto-convert text scripts into complete video drafts, complete with matching B-roll footage, voiceovers, AI avatars, background tracks, and automatically synchronized captions.
* **Smart Motion Tracking & Object Isolation:** Isolate subjects, remove backgrounds (Green Screen replacement without a green screen), and track motion paths with one click.
* **Neural Audio Suite:** Text-to-Speech (TTS) with 120+ natural neural voices, Automatic Voice Cloning, AI Background Noise Removal, and Auto-Ducking.
* **Automated Shorts & Reels Clipper:** Import long-form content (podcasts, webinars, YouTube videos) and let Niku Studio automatically identify highlight moments, reframing them to 9:16 vertical video with stylized auto-captions.

---

## 🚀 Features Matrix

### 🧠 1. Advanced AI Tools (Next-Gen Tech)

| Feature | Description |
| :--- | :--- |
| **Script-to-Video Generator** | Input text, articles, or prompts to automatically generate full videos with matched stock media, transitions, and AI narration. |
| **Realistic AI Avatars** | 50+ hyper-realistic digital presenters with natural lip-syncing across 40+ languages. |
| **Instant Green Screen / Masking** | AI segmenter removes static or dynamic backgrounds without requiring green screen lighting setups. |
| **AI Audio Cleanup & Voice Repair** | Removes room reverb, background noise, hums, and pop sounds in one click. |
| **Voice Cloning** | Record a 1-minute voice sample to generate custom text-to-speech narration in your own voice. |
| **Smart Cut / Jump-Cut Remover** | Automatically scans audio waveforms to delete silence, pauses, and filler words ("um", "uh"). |
| **AI Color Match & Grading** | Transfer cinematic color grading styles from any reference image/video directly onto your clip. |
| **Auto-Highlight Clipper** | Automatically clips viral-worthy moments from long videos and reformats them for TikTok, Instagram Shorts, and Reels. |

---

### ✂️ 2. Core Video Editing Tools

* **Multi-Track Timeline:** Track-based editing with magnetic snapping, rippling, sliding, and rolling edits.
* **Keyframe Animation:** Complete control over scale, rotation, opacity, position, speed ramps, and custom Bézier curves.
* **Speed Ramping:** Smooth speed curves to create dramatic slow-mo or fast-paced cinematic motion transitions.
* **4K & High-FPS Rendering:** Ultra-fast multi-threaded rendering engine leveraging GPU acceleration (NVIDIA CUDA, Apple Metal, DirectX).
* **Color Correction:** Full Lumetri-style grading with 3-Way Color Wheels, Curves (RGB, Hue vs Sat, Hue vs Hue), and custom 3D LUT support (`.cube`).
* **Multi-Camera Editing:** Sync up to 8 camera angles using waveform analysis.

---

### 🎨 3. Creative Assets, Effects & Typography

* **10,000+ Integrated Stock Library:** Built-in integration with royalty-free video stock, audio libraries, sound effects, and sticker packs.
* **Auto Dynamic Subtitles & Captions:** Customizable dynamic caption presets (MrBeast style, Alex Hormozi style, Karaoke animations).
* **Cinematic Transitions & VFX:** 500+ built-in transitions including Light Leaks, Zooms, Glitches, Wipes, Warp Speeds, and Blur Distortions.
* **3D Animated Text & Titles:** Lower thirds, titles, end screens, and 3D kinetic typography presets.

---

## 🛠️ Architecture & System Requirements

### Recommended System Specifications

| Component | Minimum | Recommended (AI Rendering) |
| :--- | :--- | :--- |
| **OS** | Windows 10/11 (64-bit), macOS 12+ | Windows 11 / macOS 14 Sonoma |
| **Processor** | Intel i5 10th Gen / AMD Ryzen 5 | Intel i9 / AMD Ryzen 9 / Apple M-Series (M1/M2/M3 Pro/Max) |
| **RAM** | 8 GB | 32 GB+ |
| **GPU** | NVIDIA GTX 1060 (4GB VRAM) | NVIDIA RTX 4070 / Apple Neural Engine (16GB+ VRAM) |
| **Storage** | 10 GB SSD free space | NVMe PCIe M.2 SSD (50 GB+ free) |

---

## 📥 Quick Start & Installation

### Option 1: Quick Install Script (CLI)

```bash
# Clone the repository
git clone https://github.com/nikustudio/editor.git
cd editor

# Install dependencies and build setup
npm run setup

# Launch Niku Studio Studio
npm start
```

### Option 2: Desktop Executable

Download the installer for your OS directly from [Niku Studio Releases](https://nikustudio.com/releases):
* Windows (`.exe` / `.msi`)
* macOS (`.dmg` - Universal Apple Silicon & Intel)
* Linux (`.AppImage` / `.deb`)

---

## 📖 Usage Examples

### Running Script-to-Video via Niku CLI / API

```python
import niku_studio as niku

# Initialize Niku AI Engine
app = niku.NikuEngine(api_key="YOUR_API_KEY")

# Create project from script
project = app.create_project(
    script="Welcome to Niku Studio, the ultimate AI-powered video editing software designed for modern creators.",
    target_aspect_ratio="16:9",
    ai_voice="en_us_male_cinematic",
    theme="modern_tech"
)

# Render video output
project.render(output_path="./output/welcome_video.mp4", resolution="1080p", fps=60)
print("Rendering complete!")
```

---

## 🤝 Contributing

We welcome contributions from open-source developers, video engineers, and AI researchers! 
Please check out our [Contributing Guidelines](CONTRIBUTING.md) to submit pull requests, report bugs, or request features.

1. Fork the Project Repository
2. Create your Feature Branch (`git checkout -b feature/AmazingAITool`)
3. Commit your Changes (`git commit -m 'Add some AmazingAITool'`)
4. Push to the Branch (`git push origin feature/AmazingAITool`)
5. Open a Pull Request

---

## 📜 License

Niku Studio is distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more details.

---

<p align="center">
Made with ❤️ by the Niku Studio Team • <a href="https://nikustudio.com">nikustudio.com</a>
</p>
