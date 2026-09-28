# 📺 Saeid Rahman — BDIX-IPTV Wiki

> 🇧🇩 **Bangladesh & India IPTV Hub**  
> Curated live TV • HD channels • Organized playlists • Channel logos • Backup streams

---

## 📘 Welcome

Welcome to the official **Saeid Rahman BDIX-IPTV Wiki**.

This wiki explains how to use the playlist, understand its channel structure, choose compatible IPTV players, use backup streams, and understand how the playlist is maintained.

The project focuses on a **clean, organized and continuously maintained IPTV playlist** rather than simply collecting as many stream links as possible.

---

## 🚀 Quick Start

### 📡 Main Playlist

Copy the latest M3U playlist URL into your IPTV application:

```text
https://raw.githubusercontent.com/saeidrahmanbd/BDIX-IPTV/main/IPTV-Playlist.m3u
```

Use it as an **M3U Playlist / Remote Playlist / URL Playlist**, depending on your IPTV player.

> 💡 **Tip:** Use the raw playlist URL instead of downloading a local copy so your player can receive playlist updates.

---

## 🖥️ Playlist Studio

**Playlist Studio** is the companion Windows application for viewing, editing, organizing and playing IPTV playlists.

### Current version: **v2.8.2**

- 🪟 Windows portable application
- ▶️ Play IPTV streams
- 🗂️ Organize and edit playlists
- 🏷️ Manage channel names, IDs and groups
- 🖼️ Manage channel logos
- 🔎 Find duplicate/dead stream entries
- 📡 Check and verify streams
- 💾 Export cleaned playlists

**[⬇️ Download Playlist Studio v2.8.2](https://github.com/saeidrahmanbd/BDIX-IPTV/releases/latest)** · **[📋 View all releases](https://github.com/saeidrahmanbd/BDIX-IPTV/releases)**

![Playlist Studio](https://raw.githubusercontent.com/saeidrahmanbd/BDIX-IPTV/main/Playlist-Studio-screenshot.png)

---

## 🗂️ Playlist Structure

The playlist is organized into practical channel groups for easier navigation.

| 🇧🇩 Bangladesh | 🇮🇳 India & International |
|---|---|
| Bangladesh | Indian Bangla |
| Bangladesh Backup | Indian Movies |
| | Indian Music |
| | Indian Entertainment |
| | Indian News |
| | International Movies |
| | International Music |
| | International News |
| | Documentary & Wildlife |
| | Sports |
| | Kids |
| | Religious (Islamic only) |
| | Lifestyle |

> 🔁 Selected channels may contain additional **Backup** streams so another source can be tried when the primary stream is unavailable.

---

## ✨ Playlist Features

- 🧹 Clean and consistent channel metadata
- 🗂️ Organized channel categories
- 🏷️ Stable channel IDs and names
- 🔁 Multiple stream sources where useful
- 🚫 Duplicate stream cleanup
- 🖼️ Repository-hosted PNG channel logos
- 📡 Regular stream and URL maintenance
- 🇧🇩 Bangladesh channels kept in a dedicated category
- 🇮🇳 Indian channels organized by language/region
- 🆕 New channel candidates reviewed before integration
- 🗓️ EPG coverage improved as suitable sources are found
- 🔍 Automated playlist auditing
- 🛡️ Protection of curated primary entries

---

## ▶️ Compatible IPTV Players

The playlist uses standard M3U formatting and is intended for compatible IPTV applications, including:

**XCIPTV · TiviMate · OTT Navigator · IPTV Smarters · VLC · Kodi · PotPlayer · MPV · Lazy IPTV**

Player behaviour and stream compatibility can vary between applications, devices and networks.

---

## 🔁 Backup Streams

Some channels have multiple stream sources.

Example:

```text
Channel Name [1]
Channel Name [2] [Backup 1]
Channel Name [3] [Backup 2]
```

Backup entries are intended as **alternative sources for the same channel**.

If the primary stream does not work, try an available backup stream.

> The automatic updater is designed to be **backup-only**. It does not freely add unrelated channels or treat a stream URL as a channel identity.

---

## 🖼️ Channel Logos

Channel logos are maintained locally inside the repository whenever a reliable logo is available.

Current logo policy:

- ✅ Repository-hosted logos
- ✅ PNG format
- ✅ No external logo URLs in the maintained playlist
- ✅ Logo references checked during maintenance
- ✅ Ambiguous logo-name matches are not guessed automatically

This reduces broken-logo problems caused by third-party image hosting.

---

## ⚠️ Stream Availability

The playlist does **not** host or retransmit television channels.

Stream references come from third-party sources available on the internet. Therefore:

- A stream may temporarily stop working.
- URLs may expire or change.
- Availability may depend on ISP or geography.
- Different sources may have different stability.
- A working stream today may not remain available permanently.

When suitable alternatives are available, unavailable streams may be replaced or supplemented with backup sources.

---

## 🛠️ Maintenance & Quality Control

The playlist is continuously reviewed for:

- 🔗 Dead or outdated stream URLs
- ♻️ Duplicate streams
- 🏷️ Incorrect channel names
- 🆔 Incorrect or conflicting channel IDs
- 🗂️ Incorrect categories
- 🖼️ Missing, broken or mismatched logos
- 🌍 Incorrect country/channel identity
- 🔀 Same-name / different-channel collisions
- 📡 Stream availability
- 📋 Metadata consistency
- 🖼️ PNG logo integrity

A non-destructive audit also checks playlist identity, metadata conflicts, country/backup collisions and logo integrity before automated updates are committed.

---

## 🧭 Wiki Pages

| Page | Purpose |
|---|---|
| 🚀 **Quick Start** | How to load the playlist |
| 🔗 **Playlist URL** | Current M3U and playlist usage |
| 🗂️ **Playlist Structure** | Categories and organization |
| ✨ **Playlist Features** | What the playlist provides |
| ▶️ **Compatible IPTV Players** | Recommended player types and setup |
| 🔁 **Backup Streams** | How backup entries work |
| 🖼️ **Channel Logos** | Logo policy and repository structure |
| ⚠️ **Stream Availability** | Availability and troubleshooting |
| 🛠️ **Maintenance** | Quality-control and update process |
| ❓ **FAQ** | Common questions |

---

## 👤 Maintainer

**Saeid Rahman**

BDIX-IPTV is a personal IPTV organization and playlist-maintenance project focused on keeping the playlist structured, usable and easier to maintain.

---

## ⚠️ Disclaimer

This repository does **not host television channels or video content**.

The playlist contains references to streams collected from publicly available sources. Stream availability, channel names, logos and programme information may change without notice.

Users are responsible for ensuring that their use of any stream complies with applicable laws, regulations and the terms of the relevant service providers.

---

### ⭐ Useful Links

- [📦 BDIX-IPTV Repository](https://github.com/saeidrahmanbd/BDIX-IPTV)
- [📺 Latest Playlist](https://raw.githubusercontent.com/saeidrahmanbd/BDIX-IPTV/main/IPTV-Playlist.m3u)
- [🖥️ Latest Playlist Studio Release](https://github.com/saeidrahmanbd/BDIX-IPTV/releases/latest)
- [📋 All Releases](https://github.com/saeidrahmanbd/BDIX-IPTV/releases)

> **Last updated:** September 2026
