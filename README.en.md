<p align="center">
  <img src="docs/logo.png" width="96" alt="Soundboard logo">
</p>

<h1 align="center">Soundboard</h1>

<p align="center">
  <a href="README.md">Français</a> · <b>English</b>
</p>

<p align="center">
  Play your sounds in Discord and in your games, change your voice and keep an eye on your mic, without leaving the game.<br>
  Free and lightweight, for Windows 10 and 11.
</p>

<p align="center">
  <a href="https://github.com/khelyan2k/Soundboard-releases/releases/latest"><b>Download the latest version</b></a>
</p>

<p align="center">
  <img src="docs/en-playing.gif" alt="Several sounds playing, with their progress" width="900">
</p>

---

## Contents

- [Why Soundboard](#why-soundboard)
- [Installation](#installation)
- [Set up Discord (or a game)](#set-up-discord-or-a-game)
- [Features](#features)
- [Updates](#updates)
- [Uninstalling](#uninstalling)
- [FAQ](#faq)
- [Privacy](#privacy)

## Why Soundboard

- **Your sounds, your voice and your PC sound in a single mic.** Discord and your games get everything at once, and you hear it all in your headphones.
- **Built for gaming.** Shortcuts that work in-game, an on-screen overlay, and real-time audio priority: no mic dropouts, even in demanding games.
- **Lightweight.** One small program, no hidden browser, and nothing is drawn while the window is minimized.
- **Easy to set up.** The virtual mic installs in one click and is automatically named **Soundboard MIC**.
- **In English and French**, your choice.

## Installation

**You need** Windows 10 (version 2004 or later) or Windows 11, 64-bit.

1. Open the [releases page](https://github.com/khelyan2k/Soundboard-releases/releases/latest) and download `Soundboard_X.Y.Z_x64-setup.exe` (under **Assets**).
2. Run it. If Windows shows "Windows protected your PC", that is normal for a small app without a paid certificate: click **More info**, then **Run anyway**.
3. Pick your language and follow the installer. It needs no administrator rights and creates shortcuts on the desktop and in the Start menu.
4. On first launch, if the virtual mic is not there yet, Soundboard offers to install it:
   - it downloads VB-CABLE, the free virtual audio cable by [VB-Audio](https://vb-audio.com/Cable/), from its official website, and Windows checks its signature;
   - Windows asks for administrator permission (it is an audio driver);
   - in the window that opens, click **Install Driver**, then restart the PC if asked.
5. You're done. The virtual mic shows up everywhere as **Soundboard MIC**.

## Set up Discord (or a game)

<img src="docs/en-help.png" alt="Five-step Discord help inside the app" width="900">

1. In Discord: **User Settings** → **Voice & Video**.
2. **Input device**: choose **Soundboard MIC**.
3. Keep your usual headphones as the **Output device**.
4. Turn off Discord's **noise suppression**, **echo cancellation** and **automatic gain control**: they mistake music and effects for noise. Soundboard has its own noise reduction, which only applies to your voice and leaves the sounds untouched.
5. To talk with a key, use Soundboard's **push to talk** instead of Discord's (Discord's would also cut the sounds).

Same idea for a game or any other app: pick **Soundboard MIC** as the microphone. The **Discord help** button in the **Mixer** page shows these steps again.

## Features

The app has six pages: **Sounds**, **Mixer**, **Voice**, **Settings**, **What's new** and **About**.

### Your sounds

<img src="docs/en-sounds.png" alt="The Sounds page with its categories" width="900">

- Import sounds with **Import** or by dropping them into the window: MP3, WAV, OGG, FLAC, M4A/AAC, AIFF, as many as you like.
- Sort them into colored categories (arrows show up when there are many) and find them with search.
- Each sound has its own volume (up to 200%), speed and shortcut.
- Several sounds can play at once. When you click a sound that is already playing, you choose whether it restarts, overlaps or stops.
- Right-click a sound or a category to edit it. **Esc** stops everything.

### The player

- Pause and resume, and a position bar to seek in the sound.
- Speed from ×0.5 to ×2 while playing, keeping the voice pitch or not.

### Voice changer

<img src="docs/en-voice.gif" alt="Picking a voice: high, chipmunk, deep, monster, robot, radio, echo" width="900">

- Nine voices: **Normal**, **High**, **Chipmunk**, **Deep**, **Monster**, **Robot**, **Radio**, **Echo**, or **Custom** with the pitch you want (from −12 to +12 semitones).
- The effect is applied live to the voice you send to Discord and games, not to the soundboard sounds.
- Turn on **Hear myself** to listen to your changed voice in your headphones.

### In-game overlay

<img src="docs/en-overlay.gif" alt="Overlay: mic state and playing sounds, on top of the screen" width="720">

- **Mic overlay**: one glance tells you whether your mic is muted. It can show up only while you are muted.
- **Playing sounds overlay**: the sounds that are playing, with their progress.
- Turn each one on separately, pick their size and opacity, and place them anywhere with **Move**.
- Your clicks go through them, and the overlay never takes focus away from the game.
- Shown over games in **windowed** or **borderless fullscreen** mode (not exclusive fullscreen).

### Your mic

<img src="docs/en-mic.png" alt="Mic settings: noise reduction and noise gate" width="900">

- Your real mic is mixed with the sounds: Discord gets your voice and the sounds together.
- **Noise reduction**: removes hiss, keyboard and fan noise, like in OBS.
- Adjustable **noise gate** with a level meter, to mute the mic below a set level.
- **Push to talk** or **always on**, a mute/unmute shortcut (the same key can do both), and a short beep in your headphones when you mute or unmute, like in Discord.

### PC sound

- Send **all of your PC sound** to the virtual mic, like for a stream, or **only the apps you pick**.
- **Echo guard**: Discord and the apps on your list are left out, so people in the call do not hear themselves.

### The mixer

<img src="docs/en-mixer.png" alt="The mixer: sources and outputs" width="900">

- One line per source (sounds, mic, PC sound) with its level meter, and one card per output: the **virtual mic** (what Discord hears) and the **headphones** (what you hear).
- A **limiter** on each output: no clipping, even with the volume pushed up.
- **Mix profiles** ("Gaming", "Stream"…) applied in one click or with a shortcut.

### Shortcuts

- One shortcut per sound, one to stop everything, and more for the mic and the profiles.
- Single keys, combinations with Ctrl, Alt or Shift, numeric keypad, F13 to F24, side mouse buttons and mouse wheel.
- They work in-game, without blocking the key in the game.

### Every day

- Closing the window does not quit: the app stays near the clock, with a menu to stop everything, turn shortcuts off or quit.
- Starts with Windows, minimized if you want.
- Language (English or French) and interface size of your choice.
- The **What's new** page lists what changes in each version.

## Updates

Soundboard checks for updates at startup and then every 6 hours. When a new version is out, a banner offers it: one click and it installs by itself. Your sounds, categories and settings are kept.

Every update is signed: the app refuses any file that does not come from this repository.

## Uninstalling

1. **Windows Settings** → **Apps** → **Installed apps** → **Soundboard** → **Uninstall**.
2. Check **Delete the application data** if you also want to erase your sounds and settings.
3. A window offers to **remove VB-CABLE** too. Answer **No** if another app uses it.

## FAQ

**My friends cannot hear the sounds.**
Check that Discord uses **Soundboard MIC** as its input device and that the **virtual mic** is on in the **Mixer**. Also turn off Discord's noise suppression.

**I cannot hear the sounds in my headphones.**
In the **Mixer**, turn the **headphones** on and check the selected device.

**My changed voice does not come through.**
The voice changer works on your mic: turn on **Use my mic** in the mic settings, in the **Mixer**.

**I cannot see the overlay in my game.**
Switch the game to **borderless fullscreen** (or windowed): Windows shows nothing on top of a game in exclusive fullscreen.

**A shortcut does not work in a game.**
Check that the game does not already use it. If the game runs as administrator, run Soundboard as administrator too.

**Windows blocked the installer.**
That is the SmartScreen filter: **More info** → **Run anyway**.

## Privacy

Soundboard runs entirely on your PC. It collects nothing, has no account, and sends your sounds and voice nowhere but the virtual mic. It only goes online to check for updates on this repository and, if you ask for it, to download VB-CABLE from vb-audio.com.
