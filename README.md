🛡️ Keyboard Command Restriction System (KCRS)

Advanced Endpoint Control for Preventing Insider Threats



📌 Overview

The Keyboard Command Restriction System (KCRS) is a security control designed to prevent malicious or unauthorized employees from executing dangerous keyboard shortcuts on corporate endpoints.

By intercepting sensitive combinations, KCRS helps protect systems from:

Unauthorized terminal access

Privilege escalation attempts

Forced shutdowns or sabotage

Attempts to bypass monitoring tools

Execution of hidden system commands


KCRS supports Windows, Linux, and macOS.




🎯 Purpose

Modern insider threats can exploit keyboard shortcuts to:

Access administrative panels

Disable monitoring tools

Elevate privileges

Exfiltrate data

Interfere with operational continuity


KCRS reduces this attack surface by monitoring, detecting, and blocking specific key combinations in real time.




🚀 Key Features

🔒 Real-time shortcut interception

🖥️ Cross-platform support (Win / Linux / macOS)

📊 Logging & SIEM integration

⚙️ Configurable policies via JSON/YAML

🔐 OS hardening compatibility

🧩 Modular architecture

🔁 Fail-safe and redundant blocking





🧭 Use Cases

Environment	Benefit

Banking / Financial Sector	Blocks internal fraud and privilege misuse
SOC-Controlled Endpoints	Ensures analyst environment integrity
Government / Critical Infrastructure	Prevents sabotage actions
Call Centers	Limits access to system internals
Data-Sensitive Workstations	Supports compliance with ISO, NIST, PCI




🛠️ Architecture

flowchart TD
    A[User Keyboard Input] --> B[Low-Level Hooks]
    B --> C[Policy Engine]
    C -->|Blocked| D[Shortcut Prevented]
    C -->|Allowed| E[System Accepts Input]
    D --> F[Logging / SIEM Forwarding]



⛔ Restricted Key Combinations

Windows

Ctrl + Shift + Esc — Task Manager

Win + R — Run Dialog

Win + X — Power Tools

Ctrl + Alt + Del — Security Options

Alt + F4 — Force Close


Linux

Ctrl + Alt + T — Terminal

Ctrl + Alt + F1–F7 — TTY Access

Alt + F2 — Command Launcher


macOS

Cmd + Space — Spotlight → Terminal

Cmd + Option + Escape — Force Quit

Cmd + Shift + G — Go to Folder




📦 Installation

Windows

pip install keyboard pywin32

Linux

sudo pip install keyboard pynput

macOS

pip install pynput



🧪 Example Python Implementation

from pynput import keyboard
import json

with open("blocked_keys.json") as f:
    BLOCKED = json.load(f)["blocked"]

current_keys = set()

def on_press(key):
    try:
        current_keys.add(key.char)
    except:
        current_keys.add(str(key))

    combo = "+".join(sorted(list(current_keys)))

    if combo in BLOCKED:
        print(f"[BLOCKED] Attempted: {combo}")
        return False  # Block shortcut

def on_release(key):
    try:
        current_keys.remove(key.char)
    except:
        current_keys.discard(str(key))

listener = keyboard.Listener(
    on_press=on_press,
    on_release=on_release
)

listener.start()
listener.join()

blocked_keys.json Example

{
  "blocked": [
    "Key.alt+Key.f4",
    "Key.cmd+Key.space",
    "Key.ctrl+Key.shift+Key.esc",
    "Key.ctrl+Key.alt+Key.t"
  ]
}



🛡️ Security Framework Alignment

Framework	Control Alignment

ISO 27001	A.9, A.12 — Access & Operations Security
NIST 800-53	AC-6, CM-6, SI-4
PCI-DSS	Section 7 — Access Control
SOX	Access restrictions & change management
Colombia (SARO / SARC / SIC)	Operational risk mitigation & personal data protection


> Note: This control is aligned with Colombian financial regulations including:

Circular Básica Jurídica (Superintendencia Financiera)

Circular Externa 007 de 2018

Ley 1581 de 2012 — Habeas Data

Decreto 1377 de 2013 — Protección de Datos




📡 SIEM Integration Example

logger -p auth.warning "KCRS Blocked shortcut: Ctrl+Alt+T"

Supports forwarding to:

Splunk

QRadar

Microsoft Sentinel

ELK / OpenSearch




⚠️ Limitations

User-space hook injection can be bypassed by kernel-level malware

High-security environments should use kernel drivers

Not a replacement for EDR, IAM, or network monitoring

Must be part of a layered security model




🗺️ Roadmap

Kernel-level interception

EDR-native integration

Central management dashboard

Machine-learning anomaly detection

Integration with Windows GPO templates




🤝 Contributing

Pull requests are welcome — please open an issue first to discuss major changes.



📄 License

MIT License © 2025
