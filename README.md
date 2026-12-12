<p align="center">
  <img src="banner.gif" alt="Banner" width="1200">
</p>

<h1 align="center">Mayukh Dey <sub>(MacTash)</sub></h1>

<p align="center">
  <b>Android malware analysis · APK reverse engineering · firmware teardowns · OSINT</b>
</p>

<p align="center">
  <a href="https://www.deysec.in"><img src="https://img.shields.io/badge/portfolio-deysec.in-111111?style=for-the-badge&logo=firefoxbrowser&logoColor=b3d16b" alt="Portfolio"></a>
  <a href="https://loop.runs-on.dev/"><img src="https://img.shields.io/badge/notes-loop.runs--on.dev-111111?style=for-the-badge&logo=rss&logoColor=b3d16b" alt="Loop"></a>
  <a href="https://tryhackme.com/p/MacTash"><img src="https://img.shields.io/badge/TryHackMe-MacTash-111111?style=for-the-badge&logo=tryhackme&logoColor=red" alt="TryHackMe"></a>
</p>

<p align="center">
  <a href="https://x.com/MacInTheLoop"><img src="https://img.shields.io/badge/X-@MacInTheLoop-111111?style=flat-square&logo=x&logoColor=white" alt="X"></a>
  <a href="https://www.linkedin.com/in/mayukh-dey-3a8716277/"><img src="https://img.shields.io/badge/LinkedIn-Mayukh_Dey-111111?style=flat-square" alt="LinkedIn"></a>
  <a href="mailto:macinloop@proton.me"><img src="https://img.shields.io/badge/email-macinloop@proton.me-111111?style=flat-square&logo=protonmail&logoColor=white" alt="Email"></a>
</p>

---

## What I work on

```text
Android malware analysis      static + dynamic APK teardowns, droppers, banking trojans
APK reverse engineering       jadx, apktool, Frida, manifest and DEX-level analysis
Firmware teardowns            SPI flash dumps, resource formats, custom decompression
Threat infrastructure         smishing kits, C2 panels, Firebase-backed operations
OSINT & attribution           indexing leaks, hosting panels, operator tradecraft
AI security & red teaming     prompt injection, model and sandbox reconnaissance
```

<p align="center">
  <img src="https://img.shields.io/badge/APK_Analysis-1a1a1a?style=flat-square">
  <img src="https://img.shields.io/badge/Android_Malware-1a1a1a?style=flat-square">
  <img src="https://img.shields.io/badge/Firmware_RE-1a1a1a?style=flat-square">
  <img src="https://img.shields.io/badge/Threat_Intel-1a1a1a?style=flat-square">
  <img src="https://img.shields.io/badge/OSINT-1a1a1a?style=flat-square">
  <img src="https://img.shields.io/badge/AI_Security-1a1a1a?style=flat-square">
</p>

---

## Selected writeups

| Writeup | What it covers |
| --- | --- |
| [Inside a SITI MSD5043 Firmware Dump](https://www.deysec.in/research/inside-a-siti-msd5043-firmware-dump) | 16 MiB SPI NOR image: resource tables, a custom LZSS decoder, channel databases, and a one-frame boot video. |
| [Smishing Kit Analysis: Axis Bank Campaign](https://www.deysec.in/research/axis-bank-scam-analysis) | Flutter phishing app, an SMS-interceptor APK, and a misconfigured Firebase Realtime Database used as C2. 210 victims. |
| [The Continuous Leakage of AI Chats Persists](https://www.deysec.in/blog/the-continuous-leakage-of-ai-chats-persists) | Ten providers, ~150 live shared-chat pages still indexed by search engines. |
| [What Is BGP Hijacking?](https://www.deysec.in/blog/bgp-hijacking-explainer) | Routing fundamentals plus a three-part Telegram BGP blocking investigation. |

---

## Tooling

<p align="center">
  <img src="https://img.shields.io/badge/Python-111111?style=flat-square&logo=python&logoColor=3776AB">
  <img src="https://img.shields.io/badge/C-111111?style=flat-square&logo=c&logoColor=A8B9CC">
  <img src="https://img.shields.io/badge/Bash-111111?style=flat-square&logo=gnubash&logoColor=4EAA25">
  <img src="https://img.shields.io/badge/Linux-111111?style=flat-square&logo=linux&logoColor=FCC624">
  <img src="https://img.shields.io/badge/Android-111111?style=flat-square&logo=android&logoColor=3DDC84">
  <img src="https://img.shields.io/badge/Docker-111111?style=flat-square&logo=docker&logoColor=2496ED">
  <img src="https://img.shields.io/badge/Git-111111?style=flat-square&logo=git&logoColor=F05032">
</p>

<p align="center">
  <sub><code>jadx</code> · <code>apktool</code> · <code>Frida</code> · <code>Ghidra</code> · <code>radare2</code> · <code>Burp Suite</code> · <code>Wireshark</code> · <code>binwalk</code> · <code>ffmpeg</code></sub>
</p>

---

## Projects

| Project | What it is |
| --- | --- |
| [**apkinspect**](https://github.com/MacTash/apkinspect) | Static decryptors and unpackers for packed Android APKs: XOR/AES dropper payloads, string oracles, split-array keys, dpt-shell unpacking, manifest repair. |
| [**siti-msd5043-research**](https://github.com/MacTash/siti-msd5043-research) | Firmware research artifacts for the SITI HD+ CCH-8000DEI (MStar MSD5043): acquisition tools, redacted UART captures, flash maps, verified extracts. |
| [**Vakula**](https://github.com/MacTash/Vakula) | Terminal-native geopolitical situational awareness workspace. Evidence first: the model interprets intelligence state, it never determines reality. |
| [**web-cross**](https://github.com/MacTash/web-cross) | Web vulnerability scanner that aims to produce a professional report at the end of a scan. |
| [**DorkForge**](https://github.com/MacTash/DorkForge) | Tactical OSINT query compiler for crafting, visualizing, and managing advanced search-engine dorks. |
| [**ModelHarrier**](https://github.com/MacTash/ModelHarrier) | Security scanner for Hugging Face models and repositories, with a web front end. |

---

## Loop

`loop.runs-on.dev` is where the working notes live: APK teardowns, firmware dumps, stray findings, and things that do not belong on a portfolio page.

**→ [loop.runs-on.dev](https://loop.runs-on.dev/)**

---

<p align="center">
  <a href="https://www.deysec.in">deysec.in</a> ·
  <a href="https://loop.runs-on.dev/">loop.runs-on.dev</a> ·
  <a href="https://tryhackme.com/p/MacTash">TryHackMe</a>
</p>
