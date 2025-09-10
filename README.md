# 🖥️ Codesyncer — Linux Installation Guide

Codesyncer is a cross-platform app that lets you sync, deploy, and manage code projects effortlessly.  
This guide covers **Linux installation** using an **AppImage** (recommended for portability).  

---

## 📥 Download Codesyncer AppImage

Go to the **[Releases](https://github.com/<owner>/<repo>/releases)** page and download:

- `codesyncer-x86_64.AppImage` — for most Linux systems (x86_64)
- *(Optional)* Download `CHECKSUMS.txt` to verify file integrity.

You can also download via terminal:

```bash
curl -L -o ~/Downloads/codesyncer.AppImage \
"https://github.com/<owner>/<repo>/releases/download/vX.Y.Z/codesyncer-x86_64.AppImage"

chmod +x ~/Downloads/codesyncer.AppImage
~/Downloads/codesyncer.AppImage
