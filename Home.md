# 🛰️ # ### ## # Reconnaissance Wiki

Reconnaissance is a lightweight, educational OSINT CLI framework written in Python.

⚠️ Educational & Ethical Use Only

## 📌 ## 1. Introduction

Reconnaissance is an open-source OSINT (Open Source Intelligence) command-line tool designed for:

Learning OSINT fundamentals

Practicing ethical reconnaissance

Building modular OSINT workflows

This project is not intended for illegal activities.

## 🎯 ## 2. Features

Username reconnaissance

Multi-platform checks (GitHub, Instagram, X, TikTok, Reddit)

Colored CLI output

Safe request handling

Update checking system

Termux & Linux compatible

## 🧠 ## 3. Roadmap
Current

v1.1.x – Stability & UX

Planned

v1.2.0 – Core Upgrade

Auto-update

Parallel scanning

Modular OSINT engines

Report system

🛠️ ## 4. Installation
Linux / Termux
git clone https://github.com/cinar59101/Reconnaissance.git
cd Reconnaissance
pip install -r requirements.txt
python reconnaissance.py

Requirements

Python 3.9+

requests

colorama

python-whois

requests

## ## ▶️ 5. Usage
python reconnaissance.py


Menu:

[1] Username Reconnaissance
[2] Check for updates
[0] Exit

## 🔍 ## 6. Username Reconnaissance

Checks whether a username exists on:

GitHub

Instagram

Twitter / X

TikTok

Reddit

Results:

✅ FOUND

❌ NOT FOUND

⚠️ UNKNOWN

⏱️ TIMEOUT

## 🔄 7. Update System

Reconnaissance checks GitHub Releases for newer versions.

Current behavior:

Detects new version

Prompts user

Manual update required

Auto-update is planned for v1.2.0.

📁 ## 8. Project Structure
Reconnaissance/
│
├─ reconnaissance.py
├─ requirements.txt
├─ LICENSE
└─ README.md

## ⚠️ ## 9. Legal Disclaimer

This tool is for educational purposes only.

You are responsible for how you use this software.
The author is not responsible for misuse.

## 🤝 10. Contributing

Contributions are welcome!

Bug reports

Feature ideas

Code improvements

Open a Pull Request or Issue.

## 📜 11. License

MIT License
You are free to use, modify, and distribute this project.

## 💻 12. Author
cinar59101
Student • OSINT learner • Python developer