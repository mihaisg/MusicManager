[![Website](https://img.shields.io/badge/Website-Visit_Page-60cdff?style=for-the-badge&logo=googlechrome&logoColor=black)](https://mihaisg.github.io/MusicManager/)

**The Complete MP3 Tag Editor & Music Manager for Windows 11**

[![Download from Microsoft Store](https://img.shields.io/badge/Microsoft_Store-Download_App-0067C0?style=for-the-badge&logo=windows11&logoColor=white)](https://apps.microsoft.com/store/detail/9PD099MW2HGJ?cid=DevShareMCLPCS)
![Platform](https://img.shields.io/badge/Platform-Windows_11-1e1e1e?style=for-the-badge&logo=windows&logoColor=60cdff)
![Privacy](https://img.shields.io/badge/100%25_Offline-Local_Processing-2ea043?style=for-the-badge)

Take complete control of your MP3 collection with **Music Manager** — a modern, native Windows 11 application that brings together advanced ID3v1 & ID3v2.3 tag editing, batch processing, intelligent `Tracklist.txt` file renaming, album organization, and an integrated music player in one fast, offline interface.

Whether you are organizing a newly ripped album, fixing metadata across thousands of tracks, replacing album artwork, or managing an archive of 10,000+ songs, Music Manager gives you the tools to do it all in one place.

---

## 📸 Screenshots

| | | |
| :---: | :---: | :---: |
| ![Screenshot 1](img/1.png) | ![Screenshot 2](img/2.png) | ![Screenshot 3](img/3.png) |
| ![Screenshot 4](img/4.png) | ![Screenshot 5](img/5.png) | ![Screenshot 6](img/6.png) |
| ![Screenshot 7](img/7.png) | ![Screenshot 8](img/8.png) | ![Screenshot 9](img/9.png) |
| ![Screenshot 10](img/10.png) | ![Screenshot 11](img/11.png) | ![Screenshot 12](img/12.png) |

---

## ✨ Key Features

### 🏷️ Advanced MP3 Tag Editor
Everything you need to edit and manage MP3 metadata, from single files to entire libraries:
- **ID3v1 & ID3v2.3 Support:** Strict spec-compliant tag writing for maximum compatibility across Windows, mobile devices, and legacy hardware.
- **Single & Batch Editing:** Modify individual tracks or mass-edit thousands of files simultaneously.
- **Complete Field Control:** Edit Title, Artist, Album, Album Artist, Composer, Genre, Year, Comment, and BPM.
- **Track & Disc Sequencing:** Manage current and total track/disc numbering cleanly (`1/15`, `1/1`).
- **Real-Time Field Tracking:** Monitor saved, modified, and missing metadata fields at a glance.

### 💿 Intelligent Album Renaming & Auto-Tagging
Stop manually renaming and typing metadata for every track. Drop a supported `Tracklist.txt` file into an album folder — or scan large directory trees containing hundreds of albums — and Music Manager automatically matches tracks, renames files, and populates tags.

**Automatically extracts:**
- Album Artist & Album Name
- Release Year
- Track Numbers & Track Titles
- Composer Credits

#### 1. Supported Tracklist Template (Batch File Renaming)
```text
1. Song Title 1
2. Song Title 2
3. Song Title 3
...
10. Song Title 10
```

#### 2. Supported Metadata Template (Full Auto-Tagging)
```text
Artist - Album (YYYY)
RLS - dd.mm.YYYY
Tracklist:

1. Song Title 1 (Prod. Composer)
2. Song Title 2 (Prod. Composer)
...
10. Song Title 10 (Prod. Composer)
```

### 🖼️ Automatic Album Artwork Detection
- Automatically detects local `Cover.jpg` or `Cover.png` files inside album folders.
- Embeds, replaces, or removes artwork across individual tracks, full albums, or batch selections.

### ⚡ Fast Collection Management (Local Database Cache)
Music Manager maintains a local database cache of your collection so you spend less time waiting on disk scans:

| Collection Size | Initial Scan | Subsequent Scans |
| :--- | :--- | :--- |
| ~10,000 MP3 files | ~5 minutes | **~30 seconds** |

*(Exact scan times vary depending on storage drive speed and file sizes.)*

### ▶️ Integrated Music Player & Visualizer
Audition tracks without leaving your workflow:
- Built-in audio playback engine
- Dynamically generated waveform visualizer
- Desktop player notifications
- Windows taskbar playback controls

### ↩️ In-Memory Undo & Redo
Reverse mistakes even **after** saving to disk — without cluttering your music folders with hundreds of backup files:
- Undo saved metadata edits across single files or batch operations
- Restore previously embedded album artwork
- Redo changes you have undone
- *Session-based:* Undo history stays active throughout your current app session and clears when the application closes.

### 🛡️ Reliability, UI & Privacy
- **Windows 11 Fluent Design:** Seamless Light and Dark theme support tailored to match your desktop.
- **Real-Time Activity Logging:** Inspect exact tag mutations and file operations as they happen.
- **Drag & Drop Workflow:** Drop files and directory structures straight into the app, backed by per-file error handling for batch runs.
- **100% Offline & Private:** Zero cloud uploads, zero telemetry, and no third-party data sharing. Your music collection stays entirely on your machine.

---

## 📥 Download

Get the official release directly from the Microsoft Store:

👉 **[Download Music Manager on the Microsoft Store](https://apps.microsoft.com/store/detail/9PD099MW2HGJ?cid=DevShareMCLPCS)**

---

## ⚠️ Important Notes

- **Backups:** Although Music Manager is extensively tested on large music libraries and batch operations, keeping backups of important audio files before executing major batch modifications is always recommended.
- **Undo Lifecycle:** In-memory undo/redo history persists while the application remains open and is cleared upon closing the app.

---

## 💬 Support & Feedback

Have a question, found a bug, or want to request a feature?

- **Bug Reports & Feature Requests:** [Open an Issue on GitHub](https://github.com/mihaisg/MusicManager/issues)
- **Email:** [smg.mihai@gmail.com](mailto:smg.mihai@gmail.com)

---

© SMG 2026. All rights reserved.
