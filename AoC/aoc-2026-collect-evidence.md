---
title: "AoC 2026 — Collect Evidence: Digital Forensics After the TBFC Breach"
category: AoC
date: 2026-12-04
summary: "My walkthrough of the first Advent of Cyber room: repairing CCTV video, reading network logs, recovering a browser profile, rebuilding a scrambled image, and disconnecting infected IoT devices."
tags: [AoC, TryHackMe, DFIR, Forensics, IoT, Incident Response]
published: true
---

## Overview

This is the first room of TryHackMe's Advent of Cyber event. The story: everyone left the TBFC (a coffee shop) offices while sleeping, and in the morning a breach had happened. You are the only one left, so you must collect evidence.

A digital assistant sends the evidence one piece at a time. For each piece, you must choose the right device to process it, then add the result to the case file. The goal is to find five clues about the attacker.

## Primary sources

- [TryHackMe — Advent of Cyber](https://tryhackme.com/) — the event and the room itself

## Clue 1 — Repairing the surveillance camera video

**Goal:** get the exact time of the attack.

The video from camera `CAM 07 - OFFICE` was damaged. I used the **Video Processor** to repair it. It has sliders like Denoise, Stabilization, Sharpness, Artifact Removal, and Frame Repair. After the repair finished, the video was clear, and the timestamp was visible in the corner of the picture.

- **Result:** the attack happened on **2026-12-01 at 05:43:27**.

![Clue 1 - repaired camera video](images/aoc-collect-evidence-1.png)

**Lesson:** a timestamp is the base of every investigation. It lets you build a timeline and match it with logs from other devices.

## Clue 2 — Finding the attacker's IP address

**Goal:** find the IP address of the attacker.

I used the terminal on the office server. Now I know the attack time, so I searched the network log only for that minute:

```bash
grep "05:43" /var/log/network.log
```

The log file (`network.log`) shows every visitor that connected to the network, with the time. The search gave the attacker's address.

- **Result:** the hacker IP is **197.45.82.16**.

![Clue 2 - network log](images/aoc-collect-evidence-2.png)

**Lesson:** the time from Clue 1 made the log search easy. Without a time, you must read thousands of lines. Also remember: attackers often hide behind VPNs or proxies, so an IP is a lead, not final proof.

## Clue 3 — Recovering the browser profile

**Goal:** get the hacker's name from the damaged computer.

The laptop was damaged, so I used a recovery tool to get the browser profile data. It created a file called `evidence_alias.txt`. It is a "suspect profile" file with a case ID, the date, and the source of the data ("recovered from compromised system"). The file also had the hacker's alias.

- **Result:** the hacker alias is **GBies**.

![Clue 3 - recovered alias file](images/aoc-collect-evidence-3.png)

**Lesson:** browser profiles can keep a lot of user data: accounts, history, and saved names. Even from a damaged system, recovery tools can bring back useful evidence.

## Clue 4 — Rebuilding the evidence image

**Goal:** restore a scrambled image and find where it was taken.

The file `IMG_7783.jpg` was scrambled. The assistant said to rebuild it on a device that can handle heavy processing without overheating. I used the **Image Rebuilder**. It checked the file signature, file structure, data blocks, and image recovery, and all of them were valid. After the repair, the picture showed a map with a red pin.

- **Result:** the location is **Wareville**.

![Clue 4 - rebuilt image](images/aoc-collect-evidence-4.png)

**Lesson:** the right tool for the job matters. A heavy task like image reconstruction needs a strong device. Also, a recovered image can show the location, and image metadata can give even more details.

## Clue 5 — Disconnecting the infected IoT devices

**Goal:** stop the attacker from controlling the office network.

The QR code was supposed to lead to the attacker's evidence. But it was a trap: the email was sent by the hacker, and he took control of most of the devices. All the office screens now showed the hacker's logo. He can still reach anything connected to the network.

The assistant said to find the **three IoT devices** and disconnect them quickly. It also warned not to confuse IoT devices with embedded devices. IoT devices do one specific job and connect to Wi-Fi. Embedded devices do not need a connection to the office network.

I disconnected:

- **The printer** — an IoT device
- **The thermostat** — an IoT device
- **The media player**

![Clue 5 - hacked office devices](images/aoc-collect-evidence-5.png)

**Lesson:** IoT devices are often the weak point. They are easy to forget, rarely updated, and many use default passwords. In an incident, isolate infected devices from the network first, so the attack cannot spread.

## Defensive lessons

- **Never scan unknown QR codes or open unexpected emails.** Check the link before you open it. This is how the attacker got control in this story.
- **Keep a timeline.** Start with the attack time, then connect every other clue to it.
- **Preserve evidence.** Work on copies and write down every step, so the evidence stays valid.
- **Contain first, investigate after.** When devices are still infected and online, disconnect them to stop the spread.
- **Secure IoT devices.** Change default passwords, update firmware, and put IoT devices on a separate network segment.

## Key takeaways

This room showed me a simple DFIR flow: collect evidence → analyze it → build a timeline → contain the damage. The best tool is the one that fits the evidence type: video, logs, browser data, or images.