<p align="center">
  <img src="https://raw.githubusercontent.com/saeidrahmanbd/BDIX-IPTV/main/Saeid%20Rahman.png" alt="Saeid Rahman BDIX-IPTV Wiki" width="100%">
</p>

# 📘 Welcome to the Saeid Rahman BDIX-IPTV Wiki

> 🇧🇩 **Bangladesh & India IPTV Hub**  
> Curated live TV • HD channels • Organized playlists • Channel logos • Backup streams

This wiki is the user guide and technical reference for the **BDIX-IPTV** playlist. It explains how to load the playlist, understand its organization, use backup streams, work with Playlist Studio, and understand how the project is maintained.

---

## 🚀 Quick Start

<table>
<tr>
<td width="72%">

### 📡 Playlist URL

Copy the latest M3U URL into your IPTV player:

```text
https://raw.githubusercontent.com/saeidrahmanbd/BDIX-IPTV/main/IPTV-Playlist.m3u
```

Use it as an **M3U Playlist / Remote Playlist / URL Playlist**.

**Tip:** Use the remote URL rather than an old downloaded copy so your player can retrieve playlist updates.

</td>
<td width="28%" align="center">

### 🔗 Open Playlist

**[📺 Main M3U Playlist](https://raw.githubusercontent.com/saeidrahmanbd/BDIX-IPTV/main/IPTV-Playlist.m3u)**

</td>
</tr>
</table>

---

## 🖥️ Playlist Studio — v2.8.2

<table>
<tr>
<td width="38%" valign="top">

### Windows IPTV Toolkit

**Playlist Studio** is the companion Windows application for managing and playing M3U playlists.

- ✅ View and play channels
- ✅ Organize playlists
- ✅ Manage categories and logos
- ✅ Find duplicate/dead streams
- ✅ Scan and verify streams
- ✅ Export cleaned playlists

**[⬇️ Download Latest Release](https://github.com/saeidrahmanbd/BDIX-IPTV/releases/latest)**  
**[📋 View All Releases](https://github.com/saeidrahmanbd/BDIX-IPTV/releases)**

</td>
<td width="62%" align="center">

<img src="https://raw.githubusercontent.com/saeidrahmanbd/BDIX-IPTV/main/Playlist-Studio-screenshot.png" alt="Playlist Studio v2.8.2" width="100%">

*Playlist Studio v2.8.2 — manage, edit and play your IPTV playlist.*

</td>
</tr>
</table>

---

<table>
<tr>
<td width="50%" valign="top">

## 📁 Playlist Structure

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

> 🔁 Selected channels may contain additional **Backup** streams.

</td>
<td width="50%" valign="top">

## ⚙️ Playlist Features

- 🟢 Organized channel categories
- 🟢 Clean and consistent metadata
- 🟢 Stable channel identities
- 🟢 Multiple stream sources where useful
- 🟢 Duplicate stream cleanup
- 🟢 Local PNG channel logos
- 🟢 Regular stream maintenance
- 🟢 Bangladesh / India / international content
- 🟢 New-channel review before integration
- 🟢 EPG coverage improvement
- 🟢 Automated playlist auditing
- 🟢 Protection of curated primary entries

</td>
</tr>
</table>

---

<table>
<tr>
<td width="50%" valign="top">

## ▶️ Compatible IPTV Players

The playlist follows standard M3U formatting and can be used with compatible applications such as:

**XCIPTV · TiviMate · OTT Navigator · IPTV Smarters · VLC · Kodi · PotPlayer · MPV · Lazy IPTV**

Player behaviour may vary by device, application and network.

</td>
<td width="50%" valign="top">

## 🔁 Backup Streams

Some channels contain multiple stream sources:

```text
Channel Name [1]
Channel Name [2] [Backup 1]
Channel Name [3] [Backup 2]
```

These are alternative sources for the **same channel**.

The automatic updater is intentionally **backup-only** and does not use a stream URL alone as channel identity.

</td>
</tr>
</table>

---

<table>
<tr>
<td width="50%" valign="top">

## 🖼️ Channel Logos

Maintained logos are stored locally in the repository whenever a reliable source is available.

- ✅ PNG format
- ✅ Repository-hosted
- ✅ No external logo URLs in maintained entries
- ✅ Broken references checked
- ✅ Logo integrity audited
- ✅ Ambiguous matches are not guessed automatically

</td>
<td width="50%" valign="top">

## ⚠️ Stream Availability

BDIX-IPTV does **not** host or retransmit television channels.

Third-party stream sources may:

- temporarily stop working
- expire or change URL
- be ISP/geography restricted
- behave differently between players

Suitable alternatives may be added as backups.

</td>
</tr>
</table>

---

## 🛠️ Maintenance & Quality Control

The playlist is continuously reviewed for:

<table>
<tr>
<td width="50%" valign="top">

- 🔗 Dead or outdated URLs
- ♻️ Duplicate streams
- 🏷️ Incorrect channel names
- 🆔 Conflicting channel IDs
- 🗂️ Incorrect categories
- 🖼️ Missing or broken logos

</td>
<td width="50%" valign="top">

- 🌍 Wrong country/channel identity
- 🔀 Same-name collisions
- 📋 Metadata conflicts
- 📡 Stream availability
- 🖼️ PNG logo integrity
- 🛡️ Unexpected changes to protected entries

</td>
</tr>
</table>

> 🔍 A non-destructive audit checks channel identity, metadata conflicts, country/backup collisions and logo integrity before automated changes are committed.

---

<table>
<tr>
<td width="50%" valign="top">

## 📚 Wiki Pages

- 🚀 [Quick Start](https://github.com/saeidrahmanbd/BDIX-IPTV/wiki/Quick-Start)
- 🔗 [Playlist URL](https://github.com/saeidrahmanbd/BDIX-IPTV/wiki/Playlist-URL)
- 📁 [Playlist Structure](https://github.com/saeidrahmanbd/BDIX-IPTV/wiki/Playlist-Structure)
- ✨ [Playlist Features](https://github.com/saeidrahmanbd/BDIX-IPTV/wiki/Playlist-Features)
- ▶️ [Compatible IPTV Players](https://github.com/saeidrahmanbd/BDIX-IPTV/wiki/Compatible-IPTV-Players)

</td>
<td width="50%" valign="top">

- 🔁 [Backup Streams](https://github.com/saeidrahmanbd/BDIX-IPTV/wiki/Backup-Streams)
- 🖼️ [Channel Logos](https://github.com/saeidrahmanbd/BDIX-IPTV/wiki/Channel-Logos)
- ⚠️ [Stream Availability](https://github.com/saeidrahmanbd/BDIX-IPTV/wiki/Stream-Availability)
- 🛠️ [Maintenance](https://github.com/saeidrahmanbd/BDIX-IPTV/wiki/Maintenance)
- ❓ [FAQ](https://github.com/saeidrahmanbd/BDIX-IPTV/wiki/FAQ)

</td>
</tr>
</table>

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

**[📦 Repository](https://github.com/saeidrahmanbd/BDIX-IPTV)** ·
**[📺 Latest Playlist](https://raw.githubusercontent.com/saeidrahmanbd/BDIX-IPTV/main/IPTV-Playlist.m3u)** ·
**[🖥️ Playlist Studio](https://github.com/saeidrahmanbd/BDIX-IPTV/releases/latest)** ·
**[📋 All Releases](https://github.com/saeidrahmanbd/BDIX-IPTV/releases)**

> **Last updated: September 2026**
