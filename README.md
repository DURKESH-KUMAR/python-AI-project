# Jarvis: Python Personal Assistant

> A menu-driven command-line assistant that speaks and runs everyday tasks.

Jarvis shows a numbered menu, reads prompts aloud and runs the option you choose. This is the first version; [python-modified-AI](https://github.com/DURKESH-KUMAR/python-modified-AI) continues it.

## Features

- Web and information search
- Play YouTube videos and send WhatsApp messages
- Open Google, YouTube, WhatsApp, Instagram, Facebook and Twitter
- Translation, calendar, time and a sample marks graph
- Shut down the computer

## Files

- `new/home.py` - start here: menu and command selection
- `new/table.py` - prints the menu
- `new/speak.py` - text to speech
- `new/search.py`, `new/info.py`, `new/youtube.py`, `new/message.py` - search, video and messaging
- `new/googleweb.py`, `new/youtubeweb.py`, `new/whatsappweb.py`, `new/instagramweb.py`, `new/facebookweb.py`, `new/twitterweb.py` - open websites
- `new/calender.py`, `new/time.py`, `new/marks.py`, `new/translate.py` - utilities
- `new/kill.py`, `new/shutdown.py` - exit the program or shut down the PC

## Getting started

```bash
git clone https://github.com/DURKESH-KUMAR/python-AI-project.git
cd python-AI-project
```

```bash
pip install pyttsx3 pywhatkit tabulate matplotlib translate
cd new
python home.py
```

## Known issues

- The shutdown option turns off a Windows PC after one second. Save your work first.
- `new/translate.py` has the same name as the `translate` package it imports, so translation fails until the file is renamed.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
