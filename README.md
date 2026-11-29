# VRAM Fit

Find the fastest llama.cpp settings for your GGUF model on your GPU, then launch it with one click.

![VRAM Fit](hero.png)

- **Will it fit?** Checks every quant of a local file or Hugging Face repo against your VRAM and RAM, before you download.
- **Auto-tune** with real short benchmark runs. It starts safe and steps toward your VRAM limit without crashing.
- **One-click launch** of an OpenAI-compatible llama-server, and Connect to Continue, Kilo Code or Open WebUI (a backup is made first).
- **Free my VRAM** gets Ollama and GPU containers out of the way, and puts them back afterwards.

Measured on an RTX 4090 (24 GB) with a Ryzen 7 7700X and 64 GB of RAM: gpt-oss-120b at 64k context runs at 32.9 tok/s output and 1,470 tok/s prompt.

## Download
Get the [latest release](https://github.com/Ducks33/vramfit-releases/releases/latest).
- **Linux (any distro):** download `VRAMFit-<version>-x86_64.AppImage`, make it executable
  (`chmod +x VRAMFit-*.AppImage` or right-click → Properties → Executable) and double-click it. Nothing else to install.
  NVIDIA driver recommended; VRAM Fit uses your llama.cpp build or downloads the official one.
- **Source build:** `vramfit-<version>.tar.gz`, then `./run.sh` (needs Python 3.10+, PySide6, cryptography, psutil).
- **Windows 10/11:** coming soon, along with an AUR package.
- **Updates are one click.** VRAM Fit checks this feed once a day and shows a banner with an **Update** button.
  Every update is Ed25519-signed and verified before it is installed, and the previous version is kept as a backup.

![Update flow](update-flow.png)

## Free and Pro
- **Free:** detection, Will it fit?, one benchmark run and manual launch. Free forever, with no account needed.
- **Pro, $24 one-time** (2 PCs, lifetime updates): auto-tune, batch quant testing, saved profiles, one-click launch,
  Connect, Free my VRAM and benchmark cards. Pro has a 30-day free trial inside the app.

<a id="buy-pro"></a>
### Buy Pro
- **[Buy on Gumroad](https://ducks33software.gumroad.com/l/vramfit)**
- [Buy on itch.io](https://ducks33-software.itch.io/vram-fit)

Your license key arrives by email from Ducks33 Software within 24 hours. Paste it into Settings & license.
Questions: Ducks33-Support@proton.me

VRAM Fit is © 2026 Ducks33 Software. This repository only hosts releases; the app is not open source.
