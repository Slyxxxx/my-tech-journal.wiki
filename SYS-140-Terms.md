# SYS-140 Terms (OS Fundamentals)

29 entries, captured with [[Skimly](https://github.com/Slyxxxx/Skimly)](https://github.com/Slyxxxx/Skimly).

## Hive
*Captured 2026-10-14 04:58 PM*

**Definition:** Top-level registry area. You will mostly use HKCU and HKLM.

---

## Key
*Captured 2026-10-14 04:58 PM*

**Definition:** A folder-like container in the registry that holds values and other keys, written as a path like HKCU\Software\Microsoft\Windows\CurrentVersion\Run.

---

## Value
*Captured 2026-10-14 04:58 PM*

**Definition:** A named setting stored inside a registry key, made up of a name, a data type (like a string or number), and the data itself.

---

## HKCU
*Captured 2026-10-14 04:58 PM*

**Definition:** HKEY_CURRENT_USER: the registry hive holding settings for the user who's currently logged in, like their desktop, app preferences, and startup programs.

---

## HKLM
*Captured 2026-10-14 04:58 PM*

**Definition:** HKEY_LOCAL_MACHINE: the registry hive holding settings that apply to the whole computer and every user on it, like installed software, drivers, and system policies.

---

## regedit
*Captured 2026-10-14 04:58 PM*

**Definition:** The Registry Editor, Windows' built-in graphical program for browsing, viewing, and editing the registry.

---

## reg.exe
*Captured 2026-10-14 04:58 PM*

**Definition:** Windows' command-line tool for working with the registry: querying, adding, changing, and deleting keys and values from the terminal or a script.

---

## Handle
*Captured 2026-10-14 04:58 PM*

**Definition:** A reference a process holds to a resource. In this lab you focus on Key handles (registry).

---

## findstr
*Captured 2026-10-14 04:58 PM*

**Definition:** A Windows command-line tool that searches files or command output for a word or text pattern, like grep on Linux.

---

## reg query
*Captured 2026-10-14 10:30 PM*

**Examples:**

```
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Run"
reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System"
reg query "HKCU\Software\FileVaultLab\Mapping"
```

---

## Domain Controller
*Captured 2026-12-06 04:53 PM*

**Definition:** A server that stores a Windows network's user accounts and handles logins and permissions for every computer in the domain (it runs Active Directory).

---

## NAT
*Captured 2026-12-06 04:53 PM*

**Definition:** Network Address Translation: a router swaps the private IP addresses of devices on a home or office network for one public IP address when they talk to the internet.

---

## TCP
*Captured 2026-12-06 04:54 PM*

**Definition:** Transmission Control Protocol: a protocol that sends data reliably by setting up a connection first, then confirming each piece arrives in order and resending anything lost.

---

## Firewalls
*Captured 2026-12-06 04:54 PM*

**Definition:** Systems that filter network traffic coming in and going out based on security rules, allowing or blocking connections.

---

## EDR (Endpoint Detection and Response)
*Captured 2026-12-06 04:55 PM*

**Definition:** Security software on individual computers that watches for suspicious behavior, alerts on threats, and can isolate a device or stop an attack.

---

## DHCP
*Captured 2026-12-06 04:55 PM*

**Definition:** Dynamic Host Configuration Protocol: automatically gives devices on a network an IP address and other settings (like the gateway and DNS server) when they connect.

---

## DNS
*Captured 2026-12-06 04:55 PM*

**Definition:**

- ( Domain Name System) Resolves hostnames to IP addresses and vice versa.
- Heirarchical
- .com is the TLD (Top Level Domain)
- Root servers
  - These contain the DNS server list for all TLD DNS servers.
- Popular DNS servers
  - Binds
- Windows DNS server
- CoreDNS

---

## Reverse shells
*Captured 2026-12-06 04:55 PM*

**Definition:** The connection to the attacker is initiated on the victim’s computer and they ‘push’ the victim’s terminal (cmd prompt or shell) to the attacker's listener.

---

## Backdoor
*Captured 2026-12-06 04:55 PM*

**Definition:** A Malicouse program installed onto a computer that gives the attacker access at a later time.

**In my words:** A Malicious program installed onto a computer that gives the attacker access at a later time.

---

## Trojan Horse
*Captured 2026-12-06 04:55 PM*

**Definition:** a Malicious program disguised as a legit aplication/program

---

## Persistence
*Captured 2026-12-06 04:55 PM*

**Definition:** Techniques an attacker uses to keep access to a system after reboots or logouts, such as adding a program to the registry's Run key.

**In my words:** Maintaining access to a computer system typically meaning it can survive a reboot.

---

## RAT
*Captured 2026-12-06 04:55 PM*

**Definition:** A remote access trojan

---

## Metasploit
*Captured 2026-12-06 04:56 PM*

**Definition:** A framework for penetration testing that includes ready-made exploits and payloads for testing systems for vulnerabilities.

---

## Common Cybersecurity Issues
*Captured 2026-12-06 04:56 PM*

**Definition:** Frequent security problems such as weak or reused passwords, phishing, unpatched software, misconfigurations, and malware.

---

## Distributed Denial of Service
*Captured 2026-12-06 04:56 PM*

**Definition:** An attack where many compromised devices flood a target with traffic at once so it slows down or becomes unavailable to real users.

---

## ICMP
*Captured 2026-12-06 04:56 PM*

**Definition:** Internet Control Message Protocol: used by network devices to send error and status messages; it's what ping and traceroute use.

---

## Switch vs Hub
*Captured 2026-12-06 04:56 PM*

**Definition:**

- A hub sends incoming data out to every connected device, while a switch learns which device is on which port and sends data only to the device it's meant for.
- Switch controls where things are sent, sending things to the correct address
- Hubs broadcast whatever they receive to everyone until someone accepts it.

---

## Port
*Captured 2026-12-06 04:57 PM*

**Definition:**

- An opening to your computer
- Sockets => Network Ports
- Port 443
  - HTTPS by default
  - https://
- Port 80
  - HTTP
  - http://
- Port 21
  - FTP
  - ftp control
- Port 22
  - SSH

---

## Obfuscation
*Captured 2026-12-06 04:57 PM*

**Definition:** Deliberately making code or data hard to read or understand, used by attackers to hide malware from detection (and sometimes by developers to protect their code).

---
