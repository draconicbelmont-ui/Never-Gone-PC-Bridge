# Never-Gone-PC-Bridge
A preservation project focused on reverse-engineering the 1.1.4 binary of 'Never Gone' to facilitate a native C++ PC port.  Currently targeting Windows (Win32/x64). Looking for contributors with macOS/Metal experience to help broaden the bridge for cross-platform compatibility.

# 🌉 Never-Gone-PC-Bridge

**Project Goal:** Native C++ Reconstitution & PC Preservation  
**Target Platform:** Windows (Win32/x64)  
**Base Version:** Never Gone 1.1.4 (iOS Mach-O)

---

## 🗡️ Mission Statement
*Never Gone* is a gothic action-RPG masterpiece that stands as a spiritual successor to the hardcore "Ivalice" style of game design. Despite its brilliance, the game is currently inaccessible on modern hardware. 

**Never-Gone-PC-Bridge** is a community-led preservation project. Our mission is to reverse-engineer the decrypted 1.1.4 binary to reconstruct the original C++ logic. By building this "bridge," we intend to facilitate a friendly, native PC port that ensures this game remains playable for future generations.

## 🛠️ Technical Roadmap
Inspired by the **Ser Pounce (Rood Reverse)** project, we are following a multi-phase extraction process:

* **Phase 1: Binary Interrogation** – Mapping symbols and Cocos2d-x headers. (Status: 🟢 Complete)
* **Phase 2: Logic Lifting** – Converting ARM64 assembly into readable C++. (Status: 🟡 In Progress)
* **Phase 3: Engine Bridging** – Creating a Windows-compatible wrapper for the core game logic. (Status: ⚪ Planned)

## 🤝 How to Help
We are actively seeking collaborators with experience in:
- **Ghidra/IDA Pro** (Mach-O ARM64 analysis)
- **Cocos2d-x** engine architecture
- **Win32/DirectX** systems for the final bridge implementation

---

## ⚖️ Legal Disclaimer (Educational & Preservation Only)
This project is an independent research and preservation effort. 
1. **Ownership:** All rights to *Never Gone* belong to Hippie Game (Zijian Wu) and respective copyright holders.
2. **No Piracy:** This repository **does not** host, distribute, or link to any copyrighted game assets, encrypted binaries, or proprietary data. 
3. **Purpose:** The code provided here is for educational study and logic reconstruction purposes only. Users must provide their own legally obtained game files to utilize any tools or research developed here.
4. **Friendly Intent:** This project exists because of our deep respect for the developers. We hope to see *Never Gone* live forever on modern platforms.

---
*Dedicated to the fans on the official Zijian Wu (Woods) YouTube channel and the spirit of Ivalice preservation.*
