<div align="center">

# WhatsApp Birthday & Nameday Messenger

**Never forget a birthday again.**

A Python automation that sends a personalised WhatsApp greeting on your friends' birthdays and Latvian namedays.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-WebDriver-43B02A?logo=selenium&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp_Web-automation-25D366?logo=whatsapp&logoColor=white)
![pytest](https://img.shields.io/badge/tested_with-pytest-0A9EDC?logo=pytest&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6?logo=windows&logoColor=white)
![CS50P](https://img.shields.io/badge/CS50P-final_project-A51C30?logo=harvard&logoColor=white)

<br />

<a href="https://youtu.be/YL7r0Hn-G5Q">
  <img alt="Watch the video demo on YouTube" src="https://img.youtube.com/vi/YL7r0Hn-G5Q/maxresdefault.jpg" width="720" />
</a>

<sub>▶ Click to watch the video demo</sub>

</div>

---

## About

> [!NOTE]
> This was my final project for **[CS50P](https://cs50.harvard.edu/python/)**, Harvard's *CS50's Introduction to Programming with Python*.

I often remembered a friend's birthday, decided to text them *later*, and then forgot again. This project fixes that. It runs quietly every time the computer starts. If today is someone's birthday or nameday, it opens WhatsApp Web in the background and sends them a message.

Greetings are grouped into **tiers**. Your grandparents get a warm, formal message, and your school friends get something sillier. Each send picks a random message from that person's tier, so greetings don't repeat word for word.

## Features

- **Birthdays and namedays.** Namedays are matched automatically against the Latvian nameday calendar (`varda_dienas.csv`).
- **Five message tiers.** Each person has a tier from 1 to 5, and each tier has its own pool of messages.
- **Random message choice.** A random greeting is picked from the person's tier.
- **Runs in the background.** Headless Chrome drives WhatsApp Web without opening a visible window.
- **Sends once.** A `sent` flag on each person stops the same greeting from being sent twice.
- **Command-line management.** You add, edit and delete people and messages from the terminal.
- **Unit tests** with pytest.

## How it works

```mermaid
flowchart LR
    S[Computer startup] --> P[project.py]
    P --> J[(people.json)]
    P -->|birthday or nameday today<br/>and not yet sent| T[(tierN.json)]
    T -->|random message| W[sendmessage.py<br/>Selenium · headless Chrome]
    W --> WA[WhatsApp Web]
    W -->|mark sent| J
```

| File | Description |
|---|---|
| [`project.py`](project.py) | Entry point. Checks today's date against everyone's birthday and nameday and sends greetings that are due. |
| [`sendmessage.py`](sendmessage.py) | `Whatsapp` class. Opens WhatsApp Web with your saved Chrome profile, searches for the contact by phone number and sends the message. |
| [`people.py`](people.py) | Terminal menu to **add, edit and delete** people. Looks up namedays automatically. |
| [`messages.py`](messages.py) | Terminal menu to **add or delete** messages for each tier (1–5). |
| [`test_project.py`](test_project.py) | pytest suite covering messages, people and date matching. |

## Getting started

> [!IMPORTANT]
> The app is built for **Windows**. Data and the Chrome profile are read from `C:/Users/<you>/Documents/data` and `C:/Users/<you>/AppData/Local/Google/Chrome/User Data`.

### 1. Install

```bash
git clone https://github.com/eedvardss/Birthdays.git
cd Birthdays
pip install -r requirements.txt
```

You also need Google Chrome installed.

### 2. Prepare the data folder

Create `Documents/data/` containing:

| File | Description |
|---|---|
| `people.json` | Your contacts (starts as `[]`) |
| `tier1.json` … `tier5.json` | Message pools, e.g. `{"messages": []}` |
| `varda_dienas.csv` | Latvian nameday calendar (`DD.MM,"Name1, Name2"`) |

### 3. Log in to WhatsApp Web once

Open https://web.whatsapp.com in Chrome and scan the QR code. The session is saved in your Chrome profile, so the script can reuse it.

### 4. Add people and messages

```bash
python people.py      # add / edit / delete contacts
python messages.py    # add / delete messages per tier
```

### 5. Run on startup

Build an executable (for example with PyInstaller), press <kbd>Win</kbd> + <kbd>R</kbd>, type `shell:startup`, and drop the `.exe` into that folder. It will now run every time you log in.

Or run it manually:

```bash
python project.py
```

## Running tests

```bash
pytest test_project.py
```

## Known limitations

- Windows-only file paths.
- WhatsApp Web's DOM changes over time, so the XPath selectors in `sendmessage.py` may need updating.
- Phone numbers are validated as 8-digit Latvian numbers.

## Disclaimer

This is a personal project for automating messages from your own WhatsApp account. It is not affiliated with WhatsApp or Meta.
