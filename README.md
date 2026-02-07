# tryhackme-lofi-lfi
Step-by-step write-up for TryHackMe Lo-Fi CTF room, demonstrating Local File Inclusion (LFI) exploitation and flag capture.


# TryHackMe – Lo‑Fi CTF (Local File Inclusion)

**Author:** Chamika Jayasooriya  
**Platform:** TryHackMe  
**Category:** Web Exploitation – Local File Inclusion (LFI)  
**Difficulty:** Beginner  

## Overview
This project documents the exploitation of the **Lo‑Fi CTF room** on TryHackMe. The objective was to identify and exploit a **Local File Inclusion (LFI) / Path Traversal vulnerability** in a web application and retrieve the flag from the target system. The challenge highlights how improper input validation can lead to sensitive file disclosure.

## Lab Environment
- Attacker: Kali Linux  
- Target: TryHackMe Lo‑Fi VM  
- Network: TryHackMe VPN  
- Attack Type: Local File Inclusion (LFI)

## Methodology
1. Connected to the TryHackMe VPN using OpenVPN.
2. Deployed the vulnerable machine and obtained the target IP address.
3. Accessed the web application and identified a file inclusion parameter.
4. Tested for LFI using path traversal payloads.
5. Successfully accessed sensitive system files such as `/etc/passwd`.
6. Located and retrieved the flag file from the server.

## Exploitation Example
```text
../../../../etc/passwd
