<div align="center">

# Hi, I'm Izan

**Cybersecurity student between Argentina and Spain. I build browser tools that solve problems I actually have.**

<sub>[English](#projects) · [Español](#en-español)</sub>

</div>

I study cybersecurity and I'm into AI and how it's used on both sides of security. Most of what I learn I turn into small, careful tools: they ask for as few permissions as possible, keep your data on your machine and come with tests.

## Projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/naelserin1/offloader"><img src="https://raw.githubusercontent.com/naelserin1/offloader/main/assets/icon.svg" width="56" height="56" alt="Offloader"></a>

### [Offloader](https://github.com/naelserin1/offloader)

Save the video you're watching, or just its audio, plus the slides and documents on the page, to a folder you choose. Then watch it offline.

[![Firefox Add-ons](https://img.shields.io/amo/v/offloader?style=flat-square&label=Firefox%20Add-ons&logo=firefoxbrowser&logoColor=white&color=0a0a0a)](https://addons.mozilla.org/firefox/addon/offloader/)
[![Release](https://img.shields.io/github/v/release/naelserin1/offloader?style=flat-square&label=release&color=0a0a0a)](https://github.com/naelserin1/offloader/releases/latest)
[![Tests](https://img.shields.io/github/actions/workflow/status/naelserin1/offloader/ci.yml?branch=main&style=flat-square&label=tests)](https://github.com/naelserin1/offloader/actions)
[![Firefox users](https://img.shields.io/amo/users/offloader?style=flat-square&label=Firefox%20users&color=0a0a0a)](https://addons.mozilla.org/firefox/addon/offloader/)
[![Downloads](https://img.shields.io/github/downloads/naelserin1/offloader/total?style=flat-square&label=downloads&color=0a0a0a)](https://github.com/naelserin1/offloader/releases)

- Detects HLS, DASH and direct video by watching the page and its network traffic, never altering it
- A native helper in Python drives **yt-dlp** and **ffmpeg**: quality, audio-only, audio language, download queue
- Downloads run **sandboxed** with bubblewrap on Linux; cookies are scoped per site and deleted when done
- Supports standard AES-128 streams; **DRM is detected and never bypassed**
- Firefox and Chromium browsers on Linux, macOS and Windows, tested on all three in CI

<sub>TypeScript · WXT · Manifest V3 · Python · yt-dlp · ffmpeg · GitHub Actions</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/naelserin1/transword"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/naelserin1/transword/main/assets/logo-white.svg"><img src="https://raw.githubusercontent.com/naelserin1/transword/main/assets/logo-black.svg" width="56" height="56" alt="TransWord"></picture></a>

### [TransWord](https://github.com/naelserin1/transword)

Select a word and read its translation inside its own sentence, without switching tabs. Made for reading security courses in English.

[![Release](https://img.shields.io/github/v/release/naelserin1/transword?style=flat-square&label=release&color=0a0a0a)](https://github.com/naelserin1/transword/releases/latest)
[![Website](https://img.shields.io/badge/website-transword--app.vercel.app-0a0a0a?style=flat-square)](https://transword-app.vercel.app)
[![Downloads](https://img.shields.io/github/downloads/naelserin1/transword/total?style=flat-square&label=downloads&color=0a0a0a)](https://github.com/naelserin1/transword/releases)

- Translates the **whole sentence** and shows how that one word was rendered there, not a dictionary guess
- Explains **101 hacking terms** (payload, reverse shell, privilege escalation…) in plain Spanish
- Recognises conjugated verbs: *went* → past tense of **go**
- Seven languages with automatic detection, minimal mode and recent words kept only in your browser
- Zero runtime dependencies and a single storage permission

<sub>JavaScript · Manifest V3 · Chrome and Firefox · node:test · Vercel</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">
<p align="center"><a href="https://github.com/naelserin1/offloader"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/offloader-dark.png"><img src="assets/offloader-light.png" width="320" alt="Offloader popup listing a video with its qualities and audio languages"></picture></a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/naelserin1/transword"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/naelserin1/transword/main/assets/capturas/1-dark.png"><img src="https://raw.githubusercontent.com/naelserin1/transword/main/assets/capturas/1.png" alt="TransWord translating a word inside its sentence"></picture></a>
</td>
</tr>
</table>

## What I work with

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,python,linux,bash,git,c,docker&theme=dark" alt="TypeScript, JavaScript, Python, Linux, Bash, Git, C, Docker">
</p>

I also practise with Nmap, Wireshark, Burp Suite and Metasploit on TryHackMe and Hack The Box. Spanish is my first language; I speak English and I'm learning French and Japanese.

---

## En español

Estudio ciberseguridad entre Argentina y España. Lo que aprendo lo convierto en herramientas pequeñas y cuidadas: piden los mínimos permisos, no sacan tus datos de tu equipo y llevan pruebas.

- **[Offloader](https://github.com/naelserin1/offloader)**: guarda el vídeo que estás viendo, o solo su audio, y las presentaciones y documentos de la página, en la carpeta que elijas, para verlos sin conexión. Extensión para Firefox (en el [catálogo de Mozilla](https://addons.mozilla.org/firefox/addon/offloader/)) y navegadores Chromium, con un ayudante local que usa yt-dlp y ffmpeg de forma aislada. Linux, macOS y Windows. No salta protecciones DRM.
- **[TransWord](https://github.com/naelserin1/transword)**: seleccionas una palabra y lees su traducción dentro de su frase, sin cambiar de pestaña. Explica 101 términos de hacking en español y reconoce verbos conjugados. Para Chrome y Firefox, sin dependencias.
