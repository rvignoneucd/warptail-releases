<p align="center">
  <a href="https://warptail.app"><img src="assets/logo.png" alt="Warptail" width="160"></a>
</p>

<h1 align="center">Your Apps. Your Games. Your Dashboards. Anywhere.</h1>

<p align="center">
Warptail can stream a whole desktop, a single game or a single app from one of your computers to another.<br>
It keeps your remote sessions organized and accessible.
</p>

<p align="center">
  <a href="https://warptail.app/download/mac"><b>Download for Mac</b></a> ·
  <a href="https://warptail.app/download/windows"><b>Download for Windows</b></a> ·
  <a href="https://warptail.app/download/linux"><b>Download for Linux</b></a> ·
  <a href="https://warptail.app">warptail.app</a>
</p>

<p align="center">
  <a href="https://warptail.app"><img src="assets/hero.webp" alt="Warptail's Games page listing the games installed on a Windows PC, each with a Play button" width="900"></a>
</p>

| ~20–30 ms | Up to 120 fps | Instant |
|:---:|:---:|:---:|
| at 1440p, home network | in games | mouse input, sent as it moves |

---

## Computers: all your machines, one click away

Warptail finds your computers on your home network and through Tailscale. Each card shows whether a computer is reachable, how it's connected and its delay in milliseconds.

- Share this computer or connect to another from one window
- Uses your home network when it can, and Tailscale when you're away
- Offline mode for a plain local network, no sign-in

<a href="https://warptail.app/#features"><img src="assets/computers.webp" alt="Warptail's Computers page, which lists your computers and switches between their desktops (video on warptail.app)" width="900"></a>

<sub>Still from the video on <a href="https://warptail.app/#features">warptail.app</a>.</sub>

## Apps: skip the desktop, launch just the app

Share just the apps you want. Each app opens in its own window or tab.

- Choose which apps are shared
- Each app gets its own window/tab
- Seamless switching between apps/desktops

<img src="assets/apps.webp" alt="Warptail streaming just ZBrush from a Windows PC to a Mac, in its own window, with live stream stats" width="900">

## Games: press play, stream the game

The Games page lists what's installed on your computers. Press Play and Warptail starts the game on the host and streams only that game, not the whole desktop.

- 1080p, 1440p or 4K
- Support for H.265 or AV1 video\*
- 30, 60 or 120 fps host and client, up to 300 Mbps
- Raw mouse input for games, plus controller support
- Play games in a small window, a tab, or full screen

<a href="https://warptail.app/#features"><img src="assets/games.webp" alt="Beltane streamed from a Windows PC to a Mac with Warptail, with live stream stats (video on warptail.app)" width="900"></a>

<sub>Still from the video on <a href="https://warptail.app/#features">warptail.app</a>.</sub>

<sub>\*Available resolutions, frame rates and codecs (including 4K, H.265 and AV1) depend on the host's graphics hardware and drivers and the client device, the game, and your network. Performance figures are typical results under test conditions and are not guaranteed. Features may change before release.</sub>

## Terminals: take command

Terminal streaming opens a computer's shells in a Warptail tab. It sends text, not video, so it's quick and light on your connection.

- PowerShell, cmd, WSL and Git Bash on Windows, plus your shells on Mac and Linux
- Each terminal opens in its own tab, as many as you need
- Pick up a terminal that's already open on a Windows PC

<img src="assets/terminals.webp" alt="Warptail showing a PowerShell session from a Windows PC in tabs on a Mac" width="900">

## Dashboards: your home lab, one click away

Stop getting lost in a sea of tabs and Chrome bookmarks. With Warptail you can add web dashboards from your LAN or tailnet. Manage your Proxmox servers, custom dashboards or NAS interface, all from one app.

- Group and organize dashboards, virtual machines and other UIs
- See everything in one place with your tailnet account
- Passwords stay on each device, in the Mac Keychain or Windows' built-in web store. Warptail never syncs or uploads them.

<img src="assets/dashboards.webp" alt="Warptail's Dashboards page with web dashboards grouped into HomeLab and Work, each showing whether it's reachable" width="900">

---

## Also included

- **File transfer**: send files between the computer you're on and the one you're controlling.
- **Privacy mode**: blank the host's own screen while you use it remotely.
- **Controllers**: mouse, keyboard, Xbox and PlayStation controllers, plus an on-screen controller on iPhone and iPad. Games on the host see a standard Xbox controller.
- **Signed updates**: every update is signed and installs between sessions, never during one.
- **Low-delay sound**: Opus audio, kept in sync with the picture.

## Privacy and security

Warptail has no relay servers. Connections go directly between your devices, and your network and VPN decide who can reach them.

- **Your devices only.** Video, sound and input go straight between your own computers. On your home network the stream is protected by your host password but isn't encrypted. For remote access, use a VPN like Tailscale or WireGuard, which encrypts the connection.
- **No accounts.** There's no Warptail account, no analytics and no tracking.
- **Signed and notarized.** The Mac app is signed with an Apple Developer ID and notarized by Apple. Updates are signed and only move forward.

## Platforms

One app is both host and viewer on desktop. Share from one computer, play from any other.

| | Role | Needs |
|---|---|---|
| **Windows** | Host + viewer | Windows 10 (2004) or later, 64-bit. Best with an NVIDIA GPU for hosting. |
| **macOS** | Host + viewer | macOS 13 Ventura or later. Hosting needs an M1 or newer. |
| **Linux** | Host + viewer (early build) | An X11 desktop such as XFCE, and FFmpeg. |
| **iPhone + iPad** | Viewer | Beta via TestFlight. Best on recent iPhones and M1 iPads or newer. |

## Download

- **Mac:** [Warptail.dmg](https://warptail.app/download/mac)
- **Windows:** [Warptail-Windows.exe](https://warptail.app/download/windows)
- **Linux:** [warptail-linux](https://warptail.app/download/linux)
- **iPhone and iPad:** [join the TestFlight beta](mailto:hello@warptail.app?subject=iPhone%20%26%20iPad%20beta&body=Please%20add%20me%20to%20the%20Warptail%20TestFlight%20beta.) and we'll email you an invite.

All builds, including test builds, are on the [Releases page](https://github.com/rvignoneucd/warptail-releases/releases). Each release has `latest.txt`, signed with the release key, which the apps check for updates.

## Pricing

Free for non-commercial use, with no time limits and no feature locks. For business or commercial use, email [hello@warptail.app](mailto:hello@warptail.app). See the [terms of use](https://warptail.app/terms.html).

## Support

- Website: [warptail.app](https://warptail.app)
- Discord: [discord.gg/83CeQ5cV8y](https://discord.gg/83CeQ5cV8y)
- Email: [hello@warptail.app](mailto:hello@warptail.app)
- Legal: [privacy policy](https://warptail.app/privacy.html) · [terms of use](https://warptail.app/terms.html)

This repository holds release builds only. Warptail's source code is not public.

<sub>Performance figures are typical results in our testing, not guarantees. Works with Tailscale. Warptail is not affiliated with Tailscale, Valve, Microsoft, Sony or Apple; all trademarks belong to their owners.</sub>
