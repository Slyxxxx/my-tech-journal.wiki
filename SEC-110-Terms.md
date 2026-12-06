# SEC-110 Terms (Cybersecurity)

21 entries, captured with [[Skimly](https://github.com/Slyxxxx/Skimly)](https://github.com/Slyxxxx/Skimly).

# Week 1

## Hacktivism
*Captured 2026-10-13 02:51 PM*

**Definition:** Hacktivism is the use of computer hacking to aid or support a favored political or social group, as a way to try to support their movement. Attacks can also be carried out against smaller, more personal targets, like groups someone strongly opposes such as religious groups, drug dealers, terrorists, and more.

**Why it matters:** Whether hacktivism seems like it's doing good is all based on personal view. An attack carried out by a hacktivist (someone doing hacktivism) can end up harming way more people than intended and can cause innocent people irreparable damage.

**Source:** <https://www.fortinet.com/resources/cyberglossary/what-is-hacktivism>

---

# Week 2

## Defense in Depth
*Captured 2026-10-13 02:51 PM*

**Definition:** Defense in depth is a cybersecurity method of having multiple layers of security measures in order to protect assets. Just in case one layer gets breached, there is another layer to stop or slow down an attack. Defense in depth can be digital and physical depending on the company.

**Why it matters:** Defense in depth is extremely important because if your company gets hacked or breached, not everything gets leaked instantly. Attackers must go through multiple layers of defenses, which can either fully stop them or slow them down long enough to mitigate damage.

**Source:** <https://www.fortinet.com/resources/cyberglossary/defense-in-depth>

---

## Adversarial Thinking
*Captured 2026-10-13 02:51 PM*

**Definition:** Adversarial thinking is when you put yourself in the metaphorical shoes of a would-be attacker in order to better understand how to defend yourself/your company from outside attacks. A lot of companies outsource this to penetration testers, whose whole job is to try and attack your company to see what works and what doesn't.

**Why it matters:** Without adversarial thinking it would be extremely difficult to protect yourself/your company, as you would have no idea what to protect and how, or when things need to be changed/updated.

**Source:** <https://dl.acm.org/doi/10.1145/3769694.3771130>

---

## CIA Triad
*Captured 2026-10-13 02:51 PM*

**Definition:** The CIA triad stands for Confidentiality, Integrity, and Availability. It's a very common model used for finding vulnerabilities and creating solutions. Confidentiality is making sure that the data is kept secret/private. Integrity is making sure that the data is trustworthy and free from tampering, since it's very important to have authentic, accurate, and reliable data. Availability is making sure that people who need access to the data have a reliable connection to it, whether it's private data for the CEO or a public-facing website like a dictionary.

**Why it matters:** The CIA triad is extremely important, as without it most of the data and things we interact with wouldn't be trustworthy or reliable, and a lot of very important systems would fall apart.

**Source:** <https://www.fortinet.com/resources/cyberglossary/cia-triad>

---

# Week 3

## Salting Hashes
*Captured 2026-10-13 02:51 PM*

**Definition:** Salting a hash is when you add a random piece/string of data to a password before hashing it, causing the hashed version to be even harder to crack, unless the attacker knows what/where the salt is or the same salt is used on every password.

**Why it matters:** It's pretty important as it adds another level of protection and makes it harder for attackers to get what they want.

**Source:** <https://en.wikipedia.org/wiki/Salt_(cryptography)>

---

## Rootkits
*Captured 2026-10-13 02:52 PM*

**Definition:** A rootkit is a type of malicious software that allows attackers to gain access to a machine and steal data from it without being detected. It gives the attackers remote control of a system and can remain hidden for a long period of time, which is why rootkits are especially hard to detect and remove.

**Why it matters:** Rootkits are a dangerous type of malware that people should be aware of, and the linked source goes into detail on how to avoid them.

**Source:** <https://www.fortinet.com/resources/cyberglossary/rootkit>

---

# Week 4

## Wireshark: Export Objects → FTP-DATA
*Captured 2026-10-13 02:52 PM*

**Definition:** Export Objects is a Wireshark feature (File → Export Objects) that reassembles files that were sent across the network in a capture and lets you save them. Choosing FTP-DATA lists every file transferred over FTP, so you can pull them out of the capture and see everything sent over the wire.

**Why it matters:** Helpful shortcut for extracting FTP data so you can inspect it. My teacher recommended NOT just opening the files, as one could be the payload!

**Source:** <https://www.wireshark.org/docs/wsug_html_chunked/ChIOExportSection.html>

---

## Wireshark
*Captured 2026-10-13 02:52 PM*

**Definition:** Wireshark is a tool that allows users to see traffic on a network and each packet, as well as what protocol it uses, where it came from, where it's going, and what's inside it. You are able to filter the captures to find specific traffic, like one IP address or one protocol.

**Why it matters:** Tools like this can be helpful for good, law-abiding people but can also be used by attackers, so it's important to be aware of it and have things set up that notify you when people are sniffing your network.

**Source:** <https://www.wireshark.org/about>

---

## Burp Suite
*Captured 2026-10-13 02:52 PM*

**Definition:** Burp Suite is a cybersecurity tool made by PortSwigger. Its main tool is an intercepting proxy that sits between your browser and a website, so you can view, pause, and edit requests and responses before they go through. It also has tools for automated scanning, replaying requests, and fuzzing inputs.

**Why it matters:** Burp Suite is an extremely helpful tool that can make certain blue team tasks a lot easier. That being said, it's also a very dangerous tool that attackers can use. It's important to be aware of tools like this as they can be used for good and bad, and it should only be used on systems you have permission to test.

**Source:** <https://en.wikipedia.org/wiki/Burp_Suite>

---

# Week 5

## Plaintext
*Captured 2026-10-13 02:52 PM*

**Definition:** Plaintext is the original text data that is unencrypted and can be viewed or used without requiring a key or other decryption device.

**Why it matters:** Plaintext is what you can actually see and alter, so it's the data that actually matters to have access to (and the data you want to protect).

**Source:** <https://en.wikipedia.org/wiki/Plaintext>

---

## Encrypt/Encode
*Captured 2026-10-13 02:52 PM*

**Definition:**

- Symmetric encryption: one key that, if both the sender and receiver have it, lets them encrypt and decrypt.
- Asymmetric encryption: uses key pairs. The public key is known to everyone, so anyone with access is able to encrypt, but the private key is only known by the key owner, and they are the only one that can decrypt.

**Why it matters:** Encryption is extremely important as it makes data way more secure and reliable, and makes it hard for attackers to intercept and steal data (asymmetric encryption).

**Source:** <https://docs.google.com/presentation/d/1ZABokuKFFyoV8vW8Fb1VeLtByWgqSXTSas0Q1GNuoso/edit?slide=id.g32f6de3700e_0_38#slide=id.g32f6de3700e_0_38>

---

## Ciphertext
*Captured 2026-10-13 02:53 PM*

**Definition:** Ciphertext is the encrypted form of plaintext, and it's useless until it's decrypted.

**Why it matters:** It's the safest format for data in a transmission, because if an attacker intercepts or sniffs it, they don't have the raw plaintext and (theoretically) no way to decrypt it.

**Source:** <https://en.wikipedia.org/wiki/Ciphertext>

---

## Decrypt/Decode
*Captured 2026-10-13 02:53 PM*

**Definition:** Decryption is when someone with the right key receives encrypted data and uses the key to turn it back into usable plaintext.

**Why it matters:** Decryption is important because without it all you have is encrypted data, which is unusable (think of when files are zipped on your desktop and you need to extract them before you can actually run anything).

**Source:** <https://docs.oracle.com/cd/E19047-01/sunscreen151/806-5397/i996724/index.html>

---

# Week 6

## Steganography
*Captured 2026-10-13 02:53 PM*

**Definition:** The practice of concealing a secret message, file, or image within another non-secret file or physical object to hide/keep the communication secret (in cybersecurity it's usually files, rarely objects).

**Why it matters:** It's a method of hiding secret information/data, so you should be aware of its existence and check certain files to see if they were altered.

**Source:** <https://en.wikipedia.org/wiki/Steganography>

---

## Keys (Public/Private)
*Captured 2026-10-13 02:53 PM*

**Definition:**

- Public and private key encryption uses a matched pair of mathematical keys for secure communication.
- PUBLIC: shared with anyone/the public. Used to encrypt messages or verify digital signatures.
- PRIVATE: kept secret by the owner. Used to decrypt messages or sign digital documents.
- Think of a public suggestion box: anyone can put a message into it, but only the person with the key to the box can open it and read them.

**Why it matters:** Basic fundamental for encryption/decryption.

**Source:** <https://en.wikipedia.org/wiki/Public-key_cryptography>

---

## Caesar Cipher/Ciphers
*Captured 2026-10-13 02:53 PM*

**Definition:** An ancient encryption technique which shifts each letter a set number of places down the alphabet, wrapping back around to the start in a circle (with a shift of 3, A becomes D).

**Why it matters:** Basic fundamental for encryption/decryption (also extremely common).

**Source:** <https://en.wikipedia.org/wiki/Caesar_cipher>

---

# Week 7

## Sysinternals: Autoruns
*Captured 2026-10-13 02:53 PM*

**Definition:** Autoruns is a free Microsoft Sysinternals tool that shows every program set to run automatically on a Windows computer, like startup programs, services, scheduled tasks, and registry Run keys. You can see where each one is launched from and turn it off without deleting it.

**Why it matters:** Autoruns is super helpful for finding malware that uses persistence, since a lot of it hides in startup locations so it can survive a reboot. It's important to know where things can launch from so you can spot anything that shouldn't be there.

**Source:** <https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns>

---

## Goals of Physical Security
*Captured 2026-10-13 02:54 PM*

**Definition:** Physical security is about protecting people, buildings, and hardware from physical threats. The main goals are to deter attackers from trying in the first place, detect them if they do, delay them long enough to respond, and respond to stop them (things like locks, cameras, guards, and alarms).

**Why it matters:** Physical security is extremely important because if someone can just walk in and touch your machines, a lot of digital security doesn't matter anymore. It also ties into defense in depth since it's another layer attackers have to get through.

**Source:** <https://en.wikipedia.org/wiki/Physical_security>

---

## Common Physical Security Threats
*Captured 2026-10-13 02:54 PM*

**Definition:** Common physical security threats include tailgating (following someone through a secured door), theft of devices like laptops and phones, unauthorized access to server rooms, dumpster diving for papers with sensitive info, and leaving devices or USB drives around for people to plug in.

**Why it matters:** A lot of attacks don't need any hacking at all, just someone getting physical access, so it's important to be aware of these and train people to notice them (like not holding the door for someone you don't know).

**Source:** <https://en.wikipedia.org/wiki/Physical_security>

---

## IoT
*Captured 2026-10-13 02:54 PM*

**Definition:** IoT stands for Internet of Things, which is everyday devices that connect to the internet, like smart cameras, smart TVs, doorbells, thermostats, and even fridges.

**Why it matters:** IoT devices are a big security risk because a lot of them ship with default passwords and rarely get updated, so attackers can take them over and use them to get into a network or even build botnets for DDoS attacks.

**Source:** <https://en.wikipedia.org/wiki/Internet_of_things>

---

## Least Privilege Principle
*Captured 2026-10-13 02:54 PM*

**Definition:** The least privilege principle means giving every user, program, or account only the access it needs to do its job and nothing more (like a normal employee not having admin rights on their computer).

**Why it matters:** It's extremely important because if an account does get hacked, the attacker can only do what that account is allowed to do, which limits the damage. It goes hand in hand with defense in depth.

**Source:** <https://en.wikipedia.org/wiki/Principle_of_least_privilege>

---