# RedSimit MultiTool

Simple terminal menu tool written in Python. Combines a few networking checks, OSINT stuff, some GUI automation, and a couple external tools into one script.

This is an old project, just kept it around.

## Features

| ID | Module | What it does |
|:---|:-------|:-------------|
| 1 | Port Scanner | Scans ports on a target IP |
| 2 | IP Geolocator | Basic location lookup for an IP |
| 3 | OSINT + Update | Runs Sherlock + updates Kali packages |
| 4 | Phone Caller (GUI) | Opens callmyphone.org and automates typing with screen coordinates |
| 5 | Spam Bot | Types and sends text wherever your cursor is |
| 6 | Zphisher | Clones and launches Zphisher |
| 7 | CamPhish | Clones and launches CamPhish |
| 8 | Reverse Shell Launcher | Clones and starts a reverse shell listener |
| 99 | Albanian Hacking Tool | Clones and runs AHT |
| help | Help | Shows available commands |
| q | Quit | Exits |

## Requirements

- Python 3.7+
- git
- Unix-like system (made for Kali)
- Packages:

```bash
pip install colorama pyautogui requests
```

## Install & Run

```bash
git clone https://github.com/Simit6155/RedSimit-MultiTool.git
cd RedSimit-MultiTool
python3 main.py
```

## Notes

- **Spam Bot**: put your cursor in the input box before it starts typing
- **Phone Caller**: don't move the mouse while it's running, it uses fixed coordinates
- **External tools** (Zphisher, CamPhish, etc): the script just clones and runs them when you pick the option

## Disclaimer

Made for learning Python, basic networking/OSINT, and testing in your own lab. Only use this on systems you own or have permission to test. Don't do illegal shit.

## License

MIT
