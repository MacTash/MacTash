<p align="center">
  <img src="assets/banner-dither.webp" alt="Dithered eye glowing amber over a bone-white dot-matrix mountain range" width="800">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/wordmark-light.png">
    <img alt="Mayukh Dey / MacTash, Cybersecurity Researcher" src="assets/wordmark-dark.png" width="600">
  </picture>
</p>

<p align="center">
  I build security tools and break things (mostly the latter).<br>
  <sub>Android malware analysis · APK reverse engineering · firmware teardowns · OSINT</sub>
</p>

<p align="center">
  <a href="https://www.deysec.in"><img src="https://img.shields.io/static/v1?style=flat-square&label=&message=deysec.in&logo=firefoxbrowser&logoColor=f4c266&labelColor=0a0b0d&color=15120c" alt="deysec.in"></a>
  <a href="https://loop.runs-on.dev/"><img src="https://img.shields.io/static/v1?style=flat-square&label=&message=loop.runs-on.dev&logo=rss&logoColor=f4c266&labelColor=0a0b0d&color=15120c" alt="loop.runs-on.dev"></a>
  <a href="https://tryhackme.com/p/MacTash"><img src="https://img.shields.io/static/v1?style=flat-square&label=&message=TryHackMe&logo=tryhackme&logoColor=f4c266&labelColor=0a0b0d&color=15120c" alt="TryHackMe"></a>
  <a href="https://x.com/MacInTheLoop"><img src="https://img.shields.io/static/v1?style=flat-square&label=&message=@MacInTheLoop&logo=x&logoColor=f4c266&labelColor=0a0b0d&color=15120c" alt="X: @MacInTheLoop"></a>
  <a href="https://www.linkedin.com/in/mayukh-dey/"><img src="https://img.shields.io/static/v1?style=flat-square&label=&message=LinkedIn&labelColor=0a0b0d&color=15120c" alt="LinkedIn"></a>
  <a href="mailto:macinloop@proton.me"><img src="https://img.shields.io/static/v1?style=flat-square&label=&message=email&logo=protonmail&logoColor=f4c266&labelColor=0a0b0d&color=15120c" alt="email"></a>
</p>

## 01 / What I work on

```text
android malware   static + dynamic APK teardowns, droppers, banking trojans
apk reversing     jadx, apktool, Frida, manifest and DEX-level analysis
firmware          SPI flash dumps, resource formats, custom decompression
threat infra      smishing kits, C2 panels, Firebase-backed operations
osint             leak indexing, hosting panels, operator tradecraft
ai security       prompt injection, model and sandbox reconnaissance
```

## 02 / Selected writeups

| Writeup | What it covers |
| --- | --- |
| [Inside a SITI MSD5043 Firmware Dump](https://www.deysec.in/research/inside-a-siti-msd5043-firmware-dump) | 16 MiB SPI NOR image: resource tables, a custom LZSS decoder, channel databases, and a one-frame boot video. |
| [Smishing Kit Analysis: Axis Bank Campaign](https://www.deysec.in/research/axis-bank-scam-analysis) | Flutter phishing app, an SMS-interceptor APK, and a misconfigured Firebase Realtime Database used as C2. 210 victims. |
| [The Continuous Leakage of AI Chats Persists](https://www.deysec.in/blog/the-continuous-leakage-of-ai-chats-persists) | Ten providers, ~150 live shared-chat pages still indexed by search engines. |
| [What Is BGP Hijacking?](https://www.deysec.in/blog/bgp-hijacking-explainer) | Routing fundamentals plus a three-part Telegram BGP blocking investigation. |

## 03 / Projects

| Project | What it is |
| --- | --- |
| [**dvkpry**](https://github.com/MacTash/dvkpry) | Static decryptors and unpackers for packed Android APKs: XOR/AES dropper payloads, string oracles, split-array keys, dpt-shell unpacking, manifest repair. |
| [**siti-msd5043-research**](https://github.com/MacTash/siti-msd5043-research) | Firmware research artifacts for the SITI HD+ CCH-8000DEI (MStar MSD5043): acquisition tools, redacted UART captures, flash maps, verified extracts. |
| [**web-cross**](https://github.com/MacTash/web-cross) | Web vulnerability scanner that aims to produce a professional report at the end of a scan. |
| [**DorkForge**](https://github.com/MacTash/DorkForge) | Tactical OSINT query compiler for crafting, visualizing, and managing advanced search-engine dorks. |
| [**ModelHarrier**](https://github.com/MacTash/ModelHarrier) | Security scanner for Hugging Face models and repositories, with a web front end. |

## 04 / Tooling

**Languages** Python · C · Bash · Linux · Android · Docker · Git<br>
**Toolkit** jadx · apktool · Frida · Ghidra · radare2 · Burp Suite · Wireshark · binwalk · ffmpeg

## 05 / Loop

Working notes live at **[loop.runs-on.dev](https://loop.runs-on.dev/)**: APK teardowns, firmware dumps, stray findings, and the things that do not belong on a portfolio page.
