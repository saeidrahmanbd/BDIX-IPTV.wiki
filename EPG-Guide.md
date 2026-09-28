# 📡 EPG Guide

Electronic Programme Guide (EPG) adds programme titles, schedules and current/next programme information to compatible IPTV players.

## 🔗 EPG with BDIX-IPTV

EPG availability depends on the player, XMLTV source, channel identifiers and the current coverage of the source. The playlist itself does not guarantee EPG data for every channel.

### Recommended workflow

1. Load the latest BDIX-IPTV M3U playlist.
2. Configure a compatible XMLTV/EPG source in your player.
3. Make sure the player uses the playlist's channel identifiers where required.
4. Set the player time zone to **Asia/Dhaka** when appropriate.
5. Refresh/reload the EPG data.

## 🖥️ Player configuration

EPG settings vary by application. Look for options such as:

- EPG URL / XMLTV URL
- EPG source
- Refresh EPG
- XMLTV ID matching
- Time zone

## ⚠️ Coverage and limitations

EPG sources can change, expire, or provide incomplete coverage. A channel playing successfully does not necessarily mean that programme data is available for it.

For current project work, see **[Stream Availability](Stream-Availability)** and **[Maintenance](Maintenance)**.

## 🆘 Troubleshooting

If EPG is missing:

- reload the playlist;
- refresh the EPG database;
- verify the EPG URL;
- check XMLTV/channel-ID matching;
- verify the player's time zone;
- try again after clearing the player's EPG cache.

> BDIX-IPTV does not host television programme data. EPG sources are third-party references and may change independently of the playlist.
