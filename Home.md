# 📡 BDIX-IPTV Live Project Dashboard

<p align="center">
  <img src="https://raw.githubusercontent.com/saeidrahmanbd/BDIX-IPTV/main/assets/Saeid%20Rahman.png" alt="BDIX-IPTV — Bangladesh & India IPTV Hub" width="100%">
</p>

> 🇧🇩 **Bangladesh & India IPTV Hub** · Curated live TV · Organized playlists · Backup streams · Local logos

This Wiki is the user guide and maintenance reference for **BDIX-IPTV**.

---

# 📺 Main Playlist

**[▶️ Open Main M3U Playlist](https://raw.githubusercontent.com/saeidrahmanbd/BDIX-IPTV/main/IPTV-Playlist.m3u)**

Compatible with **XCIPTV** and other M3U-compatible IPTV players.

## 📥 Quick Access

- 📺 **[Main M3U Playlist](https://raw.githubusercontent.com/saeidrahmanbd/BDIX-IPTV/main/IPTV-Playlist.m3u)**
- 🖥️ **[Playlist Studio 3.0](https://github.com/saeidrahmanbd/BDIX-IPTV/releases/latest)**
- 🛜 **[Xtream Codes](https://github.com/saeidrahmanbd/BDIX-IPTV/blob/main/xtream/README.md)**
- 📡 **[EPG Documentation](https://github.com/saeidrahmanbd/BDIX-IPTV/blob/main/epg/README.md)**
- ⚙️ **[Sample Configuration](https://github.com/saeidrahmanbd/BDIX-IPTV/blob/main/examples/sample-config.md)**
- 📚 **[Documentation](https://github.com/saeidrahmanbd/BDIX-IPTV/blob/main/docs/README.md)**
- 📝 **[Changelog](https://github.com/saeidrahmanbd/BDIX-IPTV/blob/main/docs/CHANGELOG.md)**

---

# 🖥️ Playlist Studio 3.0

**Playlist Studio 3.0** is the Windows companion application for managing, scanning and playing IPTV playlists.

### ✨ Features

- M3U editing and organization
- Local M3U / M3U URL import
- IPTV playback
- Xtream Codes
- Stalker Portal / MAC
- Stream scanning
- EPG and logo management
- Channel metadata editing
- Save / Save As
- Fullscreen playback
- Excel reporting
- Portable Windows executable

### 🎨 Fluent Dark Interface

![Playlist Studio 3.0 — Fluent Dark Interface](https://raw.githubusercontent.com/saeidrahmanbd/BDIX-IPTV/playlist-studio-3.0-portable-build/Playlist%20Studio%203.0.png)

**[⬇️ Download Playlist Studio 3.0](https://github.com/saeidrahmanbd/BDIX-IPTV/releases/latest)**

Portable — no Python or separate VLC installation required.

---

# 🗂️ Playlist Organization

The playlist is organized into:

- 🇧🇩 Bangladesh
- 🇮🇳 Indian Bangla
- 🎬 Indian Movies
- 🎵 Indian Music
- 📺 Indian Entertainment
- 🌍 International
- 🌿 Documentary & Wildlife
- 🧒 Kids
- ☪️ Religious
- ⚽ Sports
- 🆕 New Channels
- 🔁 New Backup
- 🛟 Backup
- 🚫 Not Playing

The project focuses on **clean channel identity, consistent metadata, local logos, EPG compatibility and useful backups**.

---

# 🔍 Playlist Maintenance

Regular audits check:

- Duplicate stream URLs
- Duplicate channel numbers
- Missing `tvg-id`
- Missing `tvg-chno`
- Missing logos
- EPG mapping
- Channel-name normalization
- Stream URL structure
- New channel and backup candidates

### 🔐 Duplicate URL Rule

**Duplicate stream URLs are not allowed.**

Primary channels and backup entries are checked separately so legitimate backup streams are not unnecessarily removed.

---

# 🆕 New Channel Rules

Automatic discovery is intentionally conservative.

### Allowed candidates

- 🇧🇩 Bangladeshi channels
- 🇮🇳 Indian Bangla channels
- 🎬 Indian movie channels
- 🎵 Indian music channels

New primary candidates → **New Channels**

Additional streams → **New Backup**

### 🚫 Not automatically added

- Non-Bangladeshi news
- Sports
- Religious
- Kids
- Proxy/token URLs
- VOD streams
- Test/demo streams
- Clearly unsuitable sources

---

# 🛟 Backup Streams

Backup channels are retained intentionally.

A backup stream may be temporarily unavailable and become functional later.

> **Backup channels must not be removed simply because they fail during one check.**

---

# 📡 EPG & 🖼️ Logos

The project maintains:

- XMLTV EPG configuration
- Channel-to-EPG mapping
- Local repository-hosted logos
- Missing-logo detection
- Logo metadata consistency

Local logos are preferred where practical to reduce unnecessary external dependencies.

---

# 🔎 Stream Verification

Stream scans can report:

- **Response**
- **Unverified**
- **Restricted**
- **Dead**
- **Unreachable**
- **Unavailable**
- **Not a stream**
- **Protected**

A scan result does **not automatically mean a channel should be removed**. Results are reviewed before playlist changes.

---

# 📝 Maintenance Principles

**Practical** — solve real playlist problems.  
**Accurate** — verify before changing.  
**Conservative** — protect useful channels and backups.  
**Transparent** — document important changes.  
**Organized** — keep metadata, logos, EPG and backups consistent.

---

# 📊 Project Status

| Area | Status |
|---|---|
| 📺 Main Playlist | Curated & maintained |
| 🛟 Backup Streams | Maintained |
| 🖼️ Logos | Audited & maintained |
| 📡 EPG | Maintained |
| 🧹 Metadata | Reviewed |
| 🔍 Stream Auditing | Supported |
| 🆕 Channel Discovery | Conservative |
| 🖥️ Playlist Studio | Version 3.0 |

---

# 🛠️ Playlist Studio Workflow

```text
Open / Import
     ↓
Organize & Edit
     ↓
Check Metadata / Logos / EPG
     ↓
Scan Streams
     ↓
Review Results
     ↓
Save / Export
     ↓
Play