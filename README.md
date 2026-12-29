# Flint

![Tauri-2.0-24C8DB?style=for-the-badge&logo=tauri&logoColor=white](https://shields.io)
![React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black](https://shields.io)
![TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white](https://shields.io)
![Rust-1.85-000000?style=for-the-badge&logo=rust&logoColor=white](https://shields.io)
![WebRTC-Enabled-333333?style=for-the-badge&logo=webrtc&logoColor=white](https://shields.io)
![Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white](https://shields.io)

A local-first desktop workspace for notes, whiteboards, and real-time collaboration.

## Features

### Notes & Documents
- **Rich Text & Wiki Linking:** Create and edit notes with internal `[[wiki-style]]` links to jump between connected ideas.
- **Attachments:** Attach files directly to your workspace and reveal or save copies anytime.
- **Full-Text Search:** Search across note titles and content instantly.

### Whiteboards
- **Infinite Canvas:** Create visual whiteboards alongside your documents.
- **Note Linking:** Embed and open notes directly from the canvas.

### Organization & Workspaces
- **Local SQLite Storage:** Everything is stored locally in your workspace folder (`flint.db`)—no cloud account required to take notes.
- **Folders, Favorites & Tags:** Organize documents and canvases into nested folders, pin favorites to the sidebar, and filter by tags.
- **Trash & Recovery:** Deleted items move to the trash where you can restore them or empty them permanently.

### Real-Time Collaboration
- **Host or Join Sessions:** Share your entire workspace or a single folder over the internet using an invite code.
- **Approval & Permissions:** Approve or reject incoming join requests, and control what each participant can do (view, edit notes, edit whiteboards, create, delete, chat, or upload/download files).
- **Live Chat & File Sharing:** Message participants and share files up to 20 MB inside an active session.
- **Relay-Backed Privacy:** Session traffic routes through a TURN relay so participants' IP addresses stay private.

## Getting Started

1. Open or create a workspace folder.
2. Use the sidebar to create notes, folders, or whiteboards.
3. Open **Collaboration**, enter your display name, and click **Host** (or paste an invite code and click **Join**).
