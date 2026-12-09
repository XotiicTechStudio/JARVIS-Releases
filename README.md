# J.A.R.V.I.S. by XotiicTech

A local AI assistant for Windows, inspired by the movies. Everything runs on your own PC: your chats, memory and voice never leave it.

<p align="center"><img src="images/reactor.png" width="360" alt="The JARVIS arc reactor with its module ring"></p>

**Download:** go to [Releases](../../releases/latest) and get `JARVIS-Setup-<version>.exe`.

This repo holds only the installer and these instructions; the source code is private.

## What he does
- **Talk to him:** say "Jarvis" in a sentence, or click the arc reactor. He answers out loud and in chat.
- **Discord-call ear:** people in your voice call can say "Jarvis …" too, and cut him off.
- **Discord bot (v0.3.0):** joins your voice channel, chats in text (@mention or `/jarvis`), has a live `/jarvis-panel`, and can chat with a friend's AI bot. Nothing from Discord is kept: chats delete after 5 quiet minutes.
- **Make him yours:** change his name, wake word, personality and voice in Settings.
- **PC control** (only if you switch it on): opens apps, types, clicks, takes notes, sends Discord messages.
- **Sees your screen** when you ask him to look.
- **Web search**, a memory of you, and a coder brain that can write code.
- **The arc reactor:** JARVIS lives as a small reactor on your desktop. Right-click it to open the module ring; hover the buttons for their names.
- **Themes:** crimson (default), arc blue, emerald, gold, violet, ember and stealth, plus your own colours.
- **Updates page:** shows new versions from this repo and installs them when you click.

## Requirements
- Windows 10 or 11, 64-bit
- 16 GB RAM recommended
- An NVIDIA graphics card with 8 GB is recommended (it runs on CPU too, but slower)
- About 10 GB free space for the AI brain and voice files

## Install
1. Download `JARVIS-Setup-<version>.exe` from [Releases](../../releases/latest).
2. Optional: check it is the real file. In PowerShell:
   `Get-FileHash .\JARVIS-Setup-<version>.exe -Algorithm SHA256`
   and compare it with the SHA-256 in the release notes (also in `SHA256SUMS.txt`).
3. Run the setup. Windows may warn about an unknown publisher: click **More info → Run anyway**.
4. On first start the **Setup Guide** helps you get:
   - **Ollama** (https://ollama.com), the free program that runs the AI brains;
   - an **AI brain**, for example `qwen2.5:7b` (about 4.7 GB);
   - the **voice files** (about 200 MB).

   It asks before every download.

## Where your stuff goes
- **The program:** `C:\Program Files\JARVIS`.
- **Your data:** chats, memory and settings go in `D:\JARVIS Files\App`, or `%LOCALAPPDATA%\JARVIS` if you have no D: drive.
- **Uninstalling:** removes the program and keeps your data.

## Updating
Open **Updates** in JARVIS (or the refresh button in the reactor's ring). It checks this repo. When you click Download, the file is checked against its SHA-256 before anything runs.

## Safety
- **PC control:** off until you switch it on.
- **Before acting:** deleting files, running code, power actions and system changes ask you first.
- **People in your call:** they never get your permissions unless you allow it, and they can't touch Windows system files.
- **No real money:** the trading and coin features are simulation only.

---
Made by **XotiicTech** · https://xotiictech.net · free for personal use.
