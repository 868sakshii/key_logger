Basic Keylogger – Educational Project
Project Overview

This project demonstrates a basic keylogger implementation created for educational and cybersecurity research purposes.
The program captures keyboard input and stores it in a log file for analysis.

The goal of this project is to help understand:

How keystroke logging works

How attackers may collect user input

How security professionals detect and prevent such threats

⚠️ Disclaimer:
This project is intended strictly for educational and ethical cybersecurity learning.
Do not use this software on systems without proper authorization.

Features

Captures keyboard input

Logs keystrokes to a file

Runs in the background

Simple and lightweight implementation

Demonstrates basic monitoring techniques

Technologies Used

Programming Language: Python

Libraries:

pynput – for capturing keyboard events

datetime – for timestamping logs


Explanation:

keylogger.py – Main program that records keystrokes

logs.txt – File where keystrokes are stored

README.md – Project documentation

How It Works

The program listens for keyboard input.

Each key press is captured.

The keystroke is written into a log file.

The log file can later be analyzed for activity.
