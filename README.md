Cybersecurity Control Framework – Keyboard Command Restrictions

Overview

This repository provides a comprehensive security control framework designed to prevent unauthorized or malicious use of high-risk keyboard commands within corporate environments. These controls help minimize insider threats, reduce operational sabotage, and prevent unauthorized system access or data exfiltration by internal personnel.

The framework includes technical safeguards, monitoring scripts, endpoint protection policies, and architectural recommendations for blocking or auditing dangerous keyboard inputs, such as destructive OS commands, privilege-escalation shortcuts, and unauthorized terminal access.

This project is intended for cybersecurity teams, security engineers, SOC analysts, IT administrators, and compliance officers responsible for maintaining the integrity and resilience of corporate systems.




Objectives

Implement proactive controls to block malicious or unauthorized keyboard commands.

Protect critical systems from insider threats and intentional misuse.

Ensure compliance with organizational security policies and industry regulations.

Provide a standardized, auditable framework for endpoint command restriction.

Improve detection and response capabilities against suspicious command activity.




Threat Model

This framework focuses on preventing:

1. Malicious Employees

Attempting to destroy data (e.g., rm -rf /, formatting disks).

Escalating privileges (e.g., sudo su, powershell -nop -w hidden).

Running reverse shells or payloads.

Disabling security tools.


2. Negligent or Non-Technical Employees

Accidentally executing harmful system commands.

Triggering unauthorized macros or scripts.


3. Contractors or Temporary Staff

Accessing restricted internal tools.

Bypassing policy controls using keyboard shortcuts.




Scope of Protections

🔐 Operating Systems Supported

Windows 10/11 Enterprise

Windows Server 2016+

Linux (Ubuntu, Debian, CentOS, RHEL)

macOS (via MDM integration)


🔧 Controls Covered

High-risk command blocking

Keystroke filtering

Script execution prevention

Terminal/PowerShell restrictions

Privilege escalation lockdown

USB keyboard injection defense

Application allowlisting

Real-time monitoring and alerting




Technical Controls Implemented

1. Endpoint Keyboard Command Filtering

Blocks or restricts specific keystrokes such as:

Ctrl + Alt + T (open terminal)

Windows + R (run prompt)

Ctrl + Shift + Esc (task manager – optional)

Alt + F2 (command runner on Linux)

F12 (developer tools)


Filtering can be implemented using:

Windows Group Policy (GPO)

Keyboard Input Hooks (Python / C#)

Linux X11/Wayland keyfilter services

MDM configuration profiles (macOS)




2. Script Execution Blockers

Windows

Disable PowerShell v2

Block powershell.exe unless signed

Constrain Mode

AppLocker or WDAC policies

Disable CMD for non-admin users


Linux

Restrict /bin/bash, /usr/bin/sh

Disable root login

Shell wrappers for auditing




3. Malicious Command Detection Engine

This repository includes sample Python scripts that:

Monitor keyboard input patterns

Detect known malicious command signatures

Trigger alerts for suspicious activity

Log events to SIEM/SOC tools




4. USB Attack Surface Controls

Prevents attacks from BadUSB, Rubber Ducky, Flipper Zero, etc.:

USB HID allowlisting

Policy-based device control

Monitoring for abnormal keystroke frequency




5. Logging & SOC Integration

All events can be forwarded to:

SIEM (Splunk, QRadar, ELK)

Syslog servers

SOC dashboards

Cloud monitoring tools




Architecture

/src
   keyboard_filter/
       windows/
       linux/
       macos/
   detection_engine/
   usb_protection/
   scripts/

 /docs
   controls-policy.md
   keyboard-block-matrix.md
   windows-gpo-guide.md
   linux-hardening.md
   soc-alert-mapping.md

 /config
   app_locker/
   wdac/
   udev-rules/
   mdm-profiles/

README.md



Policy Framework

Keyboard Command Blocking Policy

Defines restricted combinations

Defines allowed administrative exceptions

Includes request/approval workflow


Monitoring Policy

Describes alert rules and triggers

Establishes behavior thresholds

Maps event IDs to SOC procedures


Incident Response Procedures

Triage suspicious keystroke activations

Validation checklist for insider threat events

Escalation matrix




Legal & Compliance Considerations

These controls support compliance for:

ISO 27001

NIST SP 800-53

CIS Controls v8

SOC 2 Trust Principles

Internal corporate regulations

Insider Threat Programs (ITP)




Deployment Requirements

Administrator privileges required

Endpoint agent installation (optional)

SIEM/SOC integration (recommended)

Existing identity governance system (IAM/AD)




How to Use This Repository

1. Review the /docs folder for the conceptual model.


2. Select the OS folder in /src/keyboard_filter/.


3. Deploy blocklists using:

Windows GPO

Linux udev/X11 rules

macOS mobile profiles



4. Deploy detection scripts if real-time monitoring is needed.


5. Forward logs to your SOC/SIEM.


6. Validate controls in accordance with the checklist in /docs.




Contributions

We welcome contributions that follow:

Secure coding standards

OS-specific best practices

Documented justification for new blocked commands

Testing validation for all proposals




License

MIT License.
