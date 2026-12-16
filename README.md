# J.A.R.V.I.S. by XotiicTech

A local AI assistant for **Windows, macOS and Linux**, inspired by the movies. Everything runs on your own computer: your chats, memory and voice never leave it.

<p align="center"><img src="images/reactor.png" width="360" alt="The JARVIS arc reactor with its module ring"></p>

**Download:** go to [Releases](../../releases/latest) and pick the file for your system:

| System | File |
|---|---|
| Windows 10/11 (64-bit) | `JARVIS-Setup-<version>.exe` |
| macOS (Apple Silicon, M1 or newer) | `JARVIS-<version>-macOS-arm64.dmg` |
| Linux (x86-64) | `JARVIS-<version>-Linux-x86_64.AppImage` (on hold: the latest Linux build is older) |

This repo holds only the downloads and these instructions; the source code is private.

## What he does
- **Talk to him:** say "Jarvis" in a sentence, or click the arc reactor. He answers out loud and in chat. Say just "Jarvis" and he answers "Yes?" and waits.
- **Discord bot:** joins your voice channel and hears everyone in the call (including Discord's encrypted calls), chats in text (@mention or `/jarvis`), has a live `/jarvis-panel`, and can chat with a friend's AI bot. Nothing from Discord is kept: chats delete after 5 quiet minutes.
- **Discord page:** live stats, everyone in the call, and a feed of what the bot hears, thinks and says. Test mode lets the bot hear you too, so you can test it alone.
- **Make him yours:** keep J.A.R.V.I.S. or give him your own name (the first setup asks, or Settings). The name shows everywhere in the app. Change his wake word, personality and voice too.
- **His blue hologram face:** ships with every install and is what you see by default. Prefer the arc reactor, just the floating orb, or one app with everything (the web panel)? Pick it in Settings.
- **NEXORA, paper trading (Windows):** his trading app with bots that trade stocks and crypto with **paper money** at the market open. Market hours in your own time zone, the watchlist, past days, All charts and an "are the bots worth it?" scorecard. Ask him "how did the bots do today?": he reads the results and can't trade.
- **3D printing (Windows):** he makes 3D models in Blender (real things use real measurements he looks up first, or model from a picture you show him), slices with your own eufyMake presets, checks they fit the AnkerMake M5, and prints only after you say yes.
- **Uses your PC step by step:** "open notepad and type hello": he looks, clicks, types and checks until it's done. Esc stops him; risky steps ask you first. He can also draw in Paint.
- **Learns:** a Learn page where he studies a topic on the web (5 minutes up to all night) and keeps notes you can read and delete.
- **PC control** (only if you switch it on): opens apps, types, clicks, takes notes, sends Discord messages. Each system uses its own tools.
- **Sees your screen** when you ask him to look.
- **Web search**, a memory of you, and a coder brain that can write code.
- **Game mode:** frees the graphics card while you play a full-screen game.
- **The arc reactor (Windows):** JARVIS lives as a small reactor on your desktop. It pulses with his voice. Right-click it to open the module ring, with a mute button that stops him hearing your mic while the Discord bot still hears the call.
- **Themes (Windows):** crimson (default), arc blue, emerald, gold, violet, ember and stealth, plus your own colours.
- **Never deaf:** switching headsets or a Bluetooth drop doesn't stop him listening; he reconnects by himself.
- **Updates page (Windows):** shows new versions from this repo and installs them when you click.
- **Light when closed:** closing the window quits JARVIS completely, so nothing runs in the background (you can keep him in the tray instead). If Ollama isn't running, he starts it himself.

## Requirements
- **Windows** 10 or 11 (64-bit), **macOS** on Apple Silicon (M1 or newer), or **Linux** on x86-64
- 16 GB RAM recommended
- A graphics card with 8 GB is recommended (an NVIDIA card on Windows and Linux, or the Apple chip on a Mac). It runs on the processor too, but slower.
- About 10 GB free space for the AI brain and voice files
- **Ollama** (https://ollama.com), the free program that runs the AI brains

## Install on Windows
1. Download `JARVIS-Setup-<version>.exe` from [Releases](../../releases/latest).
2. Optional: check it is the real file. In PowerShell:
   `Get-FileHash .\JARVIS-Setup-<version>.exe -Algorithm SHA256`
   and compare it with the SHA-256 in the release notes (also in `SHA256SUMS.txt`).
3. Run the setup. Windows may warn about an unknown publisher: click **More info → Run anyway**.
4. On first start the **Setup Guide** helps you get:
   - **Ollama**;
   - an **AI brain**, for example `qwen2.5:7b` (about 4.7 GB);
   - the **voice files** (about 200 MB).

   It asks before every download.

## Install on a Mac
1. Install **Ollama** from https://ollama.com and get a brain: in Terminal, `ollama pull qwen2.5:7b`.
2. Download the `.dmg`, open it and drag **JARVIS** onto **Applications**.
3. The first time only: **right-click JARVIS → Open → Open**. The app isn't signed with a paid Apple developer account, so macOS asks once. On macOS 15 or newer, if there's no Open button: System Settings → Privacy & Security → **Open Anyway**.
4. Allow the **microphone** when macOS asks. For PC control, also allow JARVIS under System Settings → Privacy & Security → **Accessibility** and **Screen Recording**.
5. Optional: check the file in Terminal with `shasum -a 256 JARVIS-*.dmg` and compare it with the release notes.

## Install on Linux
1. Install **Ollama**: `curl -fsSL https://ollama.com/install.sh | sh`, then `ollama pull qwen2.5:7b`.
2. Download the `.AppImage`, then `chmod +x JARVIS-*.AppImage` and run it. Older systems may need `libfuse2`.
3. For the voice: `libportaudio2`. For volume and music keys: `pactl` (PulseAudio/PipeWire) and `playerctl`.
4. For PC control: an X11 session with `xdotool`, plus a screenshot tool (gnome-screenshot, spectacle, scrot or grim).
5. Optional: check the file with `sha256sum JARVIS-*.AppImage` and compare it with the release notes.

On a **Mac**, JARVIS is a full app like on Windows: the same pages, the Setup Guide on first start, his hologram, the floating dock, a System Overview widget, colour themes and an icon in the menu bar. If you made his picture face on your Windows PC, bring it over in **Settings → Hologram face** (load the two face files, or get them from your linked PC).

On **Linux**, JARVIS's screen is his command center in your browser. It only listens on your own computer, with a secret key that changes every launch.

## What works where
| Feature | Windows | macOS | Linux |
|---|---|---|---|
| Chat, memory, approvals, assistant, Discord page | ✔ | ✔ | ✔ |
| Voice (wake word, speech, spoken replies) | ✔ | ✔ | ✔ (PortAudio) |
| Discord bot, including encrypted calls | ✔ | ✔ | ✔ |
| Open apps, websites, search | ✔ | ✔ | ✔ |
| Volume, music keys | ✔ | ✔ | ✔ (pactl, playerctl) |
| Lock, sleep, restart, shut down (needs your OK) | ✔ | ✔ | ✔ |
| Full PC control (mouse, keyboard, screen) | ✔ | ✔ (Accessibility) | ✔ (X11 + xdotool) |
| Game mode | ✔ | ✔ | ✔ |
| Hearing PC audio (Discord through your speakers) | ✔ | needs BlackHole (free)* | ✔ |
| Desktop reactor and module ring | ✔ | – | – |
| Blue hologram face, your own assistant name | ✔ | ✔ | ✔ (name) |
| NEXORA page (paper trading results) | ✔ | ✔ (if NEXORA runs on that Mac) | ✔ (web) |
| 3D models, slicing and printing (AnkerMake M5) | ✔ | – | – |
| Linked PCs (one JARVIS across your PCs) | ✔ | ✔ | – |
| In-app updates | ✔ | download the new build | download the new build |

\* The Discord bot hears calls directly, so most people don't need this.

When something isn't available on your system, JARVIS says "Not done: …" with the reason. He doesn't pretend.

## Linked PCs (Windows + Mac)
Link your PCs and JARVIS works across them over the internet: ask your Mac something from your Windows PC ("Jarvis, ask my Mac how much storage is left"), send a chat to the other PC and carry on there, or copy his face to the Mac.

1. Install **Tailscale** (https://tailscale.com, free for personal use) on both PCs and sign in with the **same account**.
2. In JARVIS on both: **Settings → Linked PCs → Link this PC with my other PCs**. Allow it if the firewall asks.
3. On one PC press **Show a pairing code**. On the other, type that PC's Tailscale address (`100.x.y.z`, shown in the Tailscale menu) and the code, then press **Link**.
4. To send a chat: open it in **Chat** and press **Send to my other PC**.

How it stays safe:
- Off until you turn it on. It only works between your own Tailscale devices, which encrypts everything; no router ports are opened.
- The pairing code works once, for 10 minutes, and dies after 5 wrong tries.
- Every message is signed, so it can't be faked or replayed.
- Each PC keeps its own rules. A linked PC can't use tools unless you allow it on that PC (and never ones that need your OK), and it can never approve anything.
- **Unlink** in Settings removes the other PC's key at once.

## Where your stuff goes
- **Windows:** the program is in `C:\Program Files\JARVIS`. Your chats, memory and settings go in `D:\JARVIS Files\App`, or `%LOCALAPPDATA%\JARVIS` if you have no D: drive. Uninstalling removes the program and keeps your data.
- **macOS:** `~/Library/Application Support/JARVIS`; files and screenshots in `~/Documents/JARVIS Files`.
- **Linux:** `~/.local/share/jarvis`.

## Updating
- **Windows:** open **Updates** in JARVIS (or the refresh button in the reactor's ring). It checks this repo. When you click Download, the file is checked against its SHA-256 before anything runs. Your chats, memories and settings are backed up first (the last 3 backups are kept); if the backup fails, the update doesn't run.
- **Mac and Linux:** download the new file from [Releases](../../releases/latest) and replace the old one. Your data stays where it is.

## Safety
- **PC control:** off until you switch it on. Emergency stop: push the mouse into the top-left corner.
- **Before acting:** deleting files, running code, power actions and system changes ask you first. Sleep, restart and shut down only come up when you ask for them in plain words.
- **People in your call:** they never get your permissions unless you allow it, and they can't touch system files.
- **No real money:** NEXORA trades paper money only. Real-money trading is locked, and JARVIS himself has no way to trade.

---
Made by **XotiicTech** · https://xotiictech.net · free for personal use.
