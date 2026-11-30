# Astral

Download [Astral-desktop.zip](./Astral-desktop.zip), extract it, and open the enclosed `astral` directory before running the commands below.

Astral turns the Spotify desktop player into a fullscreen constellation of synchronized lyrics. Use **Space** to pause, **← / →** to seek, **H** for lyrics only, and **A** for appearance. Minimalist mode slows decorative motion and targets 15 frames per second. The built-in demo runs offline.

## Install on Linux

Install the Spotify desktop client and sign in. Use your graphical desktop session. Astral reads Spotify through MPRIS and listens to its audio stream through PulseAudio or PipeWire's PulseAudio compatibility service.

On Arch or EndeavourOS:

```sh
sudo pacman -S --needed pyside6 python-numpy playerctl libpulse
python astral.py
```

On Ubuntu 24.04, Linux Mint 22, or Debian 12/13:

```sh
sudo apt install python3-venv playerctl pulseaudio-utils libxcb-cursor0 libegl1
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-linux.txt
.venv/bin/python astral.py
```

On Fedora Workstation:

```sh
sudo dnf install python3 python3-pip playerctl pulseaudio-utils xcb-util-cursor
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-linux.txt
.venv/bin/python astral.py
```

Run commands in the project directory. If your Spotify installation does not supply a launcher on PATH, open the desktop player yourself. Check detection with `playerctl -l`. Append `--demo` to the Astral launch command for an offline test.

## Install on Windows

Use Windows 10 or 11 x64, 64-bit Python 3.12 and the signed-in Spotify desktop client. Download and extract the repository, open PowerShell in the folder containing astral.py, and run:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-windows.txt
.\.venv\Scripts\python.exe astral.py
```

Use the last command on subsequent launches. Windows reads Spotify's system media session. Audio effects use the default output device's WASAPI loopback, so other audible apps can influence them.

## Playback

Live mode sends the current title, artist, album and duration to LRCLIB to find timestamped lyrics. Availability varies by recording. Astral estimates individual word timings within each synchronized line. Audio analysis stays local. The Queue accepts Spotify track links and lasts for the current session. Press F1 for shortcuts.

Bundled STIX and Computer Modern fonts include their licenses in the fonts directory. The graphical demo has been exercised on Arch Linux. Live Spotify behavior depends on the installed client, desktop session and output device.
