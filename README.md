<div align="center">

<img src="app-icon.png" alt="MirrorSim icon" width="96">

# MirrorSim

Mirror your iPhone to Windows over AirPlay, with audio, in a clean device frame.

[![Latest release](https://img.shields.io/github/v/release/Mahcks/MirrorSim?include_prereleases&sort=semver&label=release&style=flat-square)](https://github.com/Mahcks/MirrorSim/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/Mahcks/MirrorSim/ci.yml?branch=main&label=CI&style=flat-square)](https://github.com/Mahcks/MirrorSim/actions)
[![License](https://img.shields.io/github/license/Mahcks/MirrorSim?style=flat-square)](LICENSE)
[![Downloads](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FMahcks%2FMirrorSim%2Fbadges%2Fdownloads.json&style=flat-square)](https://github.com/Mahcks/MirrorSim/releases/latest)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D6?style=flat-square&logo=windows&logoColor=white)

<img src="docs/images/demo.gif" alt="An iPhone mirrored live by MirrorSim, scrolling the MirrorSim GitHub page, recorded with MirrorSim's own GIF export" width="360">

<a href="https://github.com/Mahcks/MirrorSim/releases/latest"><img src="https://img.shields.io/badge/Download-Installer-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Download the installer"></a>
<a href="https://github.com/Mahcks/MirrorSim/releases/latest"><img src="https://img.shields.io/badge/Download-Portable%20(.zip)-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Download the portable zip"></a>

</div>

MirrorSim is a free, open source AirPlay receiver for Windows. It shows your iPhone in a floating device frame, plays its audio through your PC, and can take screenshots and record MP4, WebM or GIF. It has no watermark, no account and no paid tier, and it doesn't need Bonjour for Windows or any other receiver installed.

I built it because I wanted something I could use for bug repros, app demos and store screenshots without cropping a receiver window or borrowing a Mac. The GIF above was recorded with MirrorSim.

## Getting started

Download the installer or the portable zip from [Releases](https://github.com/Mahcks/MirrorSim/releases/latest), or use winget:

```powershell
winget install Mahcks.MirrorSim
```

Then:

1. Open MirrorSim and click **Start listening**.
2. On your iPhone, open Control Center and tap **Screen Mirroring**.
3. Pick **MirrorSim** and approve the trust prompt if it shows up.

Your iPhone and PC need to be on the same Wi-Fi network. If Windows Firewall asks, allow MirrorSim on private networks.

MirrorSim needs Windows 10 or later (x64).

## Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/minimal-portrait.png" alt="Minimal mode: a floating iPhone frame mirroring the Weather app" width="240"><br>
      <sub>Minimal mode</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/preferences.png" alt="The Preferences panel open inside Minimal mode" width="240"><br>
      <sub>Preferences</sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="docs/images/minimal-landscape.png" alt="Minimal mode in landscape, mirroring Apple Maps" width="520"><br>
      <sub>Landscape</sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="docs/images/console.png" alt="Console mode with the live iPhone preview, session panel, and stream stats" width="760"><br>
      <sub>Console mode</sub>
    </td>
  </tr>
</table>

## Features

- Screen mirroring over Wi-Fi, following the iPhone between portrait and landscape (with a manual rotate if you need it)
- iPhone audio through your PC, with mute, its own volume, optional iPhone volume following, and stereo or mono output
- Screenshots to disk, the clipboard or both
- Recordings in MP4, WebM or GIF, with iPhone audio, a countdown, pause/resume and a live file size
- An optional device frame (black, silver, gold or blue) on a solid or gradient background for screenshots and recordings
- Two views: Minimal, which is just the device and a small toolbar, and Console, which adds connection state, stream diagnostics and capture history
- Device access controls: ask every time, remember approved iPhones, or only allow known ones
- Always-on-top window, fullscreen and rebindable shortcuts
- In-app updates and a diagnostics export for bug reports

Video and audio are processed locally. There are no ads or analytics, and nothing you mirror is uploaded anywhere. See [PRIVACY.md](PRIVACY.md) for the details.

## Install notes

Release builds are currently unsigned, so SmartScreen will probably warn the first time you run MirrorSim. Click **More info** and then **Run anyway**. Only download from [GitHub Releases](https://github.com/Mahcks/MirrorSim/releases/latest); each release has a `checksums.txt` with SHA-256 hashes if you want to verify the file. I've applied for free code signing through SignPath Foundation, and [CODE_SIGNING.md](CODE_SIGNING.md) has the current status.

Each release has:

- `MirrorSim_<version>_x64-setup.exe`, the installer most people want (there's also an `.msi`)
- `MirrorSim-portable-<version>.zip`, which you extract anywhere and run `MirrorSim.exe` from

To update, use **Preferences > Support > Check for updates**, then **Restart to update** once you're done mirroring. Updates are signature-checked before they install. That's separate from Windows code signing, so it won't make the SmartScreen warning go away.

## Usage

### Captures

Captures go to `%USERPROFILE%\Pictures\MirrorSim\` by default, named like `mirrorsim_screenshot_20261221_143005.png` and `mirrorsim_recording_20261221_143005.mp4`. Screenshots and recordings each have their own folder, filename and frame settings under **Preferences > Capture**.

The device frame is off by default. Recordings include iPhone audio unless you turn it off, except GIFs, which are always silent and capped at 15 fps and 960 px tall.

### Audio

**Preferences > Audio** has playback on/off, iPhone volume following, MirrorSim's own volume, stereo or mono output, whether to record audio, and an optional volume normalization for recordings. Muting or turning down playback doesn't change what gets recorded.

### Keyboard shortcuts

These are the defaults. You can change them under **Preferences > Support > Keyboard Shortcuts**.

| Shortcut | Action |
| --- | --- |
| `Ctrl+S` | Screenshot |
| `Ctrl+R` | Start or stop recording |
| `Ctrl+P` | Pause or resume recording |
| `M` | Mute or unmute |
| `Ctrl+M` | Switch between Minimal and Console |
| `F`, `Ctrl+F`, double-click | Fullscreen |
| `H` | Hide or show the Minimal toolbar |
| `F1` | Diagnostics |
| `Ctrl+,` | Preferences |
| `Esc` | Close a dialog, cancel a countdown, or leave fullscreen |

### Preview quality

This only changes how the preview is drawn on your PC, not the stream your iPhone sends. You can set it under **Preferences > General**.

| Setting | Behavior |
| --- | --- |
| High quality | Smooth scaling and a slightly steadier picture. Good for demos. |
| Balanced | The default middle ground. |
| Fast | Lowest latency. It catches up to the live stream more aggressively after a stall and uses pixelated scaling. |

## Limitations

- DRM-protected video (Netflix and so on) shows up black. MirrorSim can't decrypt it. Audio and the player controls still come through.
- Auto-rotate depends on orientation info from the receiver. It follows the iPhone's screen shape, not the size of a video player inside an app. Rotate is there if it gets it wrong.
- Guest Wi-Fi isolation, VPNs and strict firewall rules can block AirPlay on the local network.
- An interrupted session is kept for up to two minutes. iOS can still drop the connection during long sleeps or network changes.
- Mac and Linux aren't supported. MirrorSim is designed and tested with iPhone. Other AirPlay senders like iPad may connect, but I don't test them.

## Troubleshooting

### The iPhone doesn't see MirrorSim

- Make sure both are on the same Wi-Fi network, and not a guest network.
- Allow MirrorSim through Windows Firewall on private networks. MirrorSim can open those settings for you.
- Turn off VPNs and proxies, and avoid VM/NAT networking.
- After changing Wi-Fi or firewall settings, use **Preferences > Network > Refresh discovery**.

### It connects but the picture is blank or lagging

- Press `F1` to open diagnostics in Console mode and look at `Buffer`, `Rate`, `Dropped`, `Queued` and `Last error`.
- Try the Fast preview setting.
- If the iPhone just woke from sleep, stop Screen Mirroring in Control Center and start it again.

### Screenshots or recording are greyed out

Capture only works once the live preview is actually showing. Wait for the picture to appear, or reconnect.

### No sound

- Check that MirrorSim isn't muted and its volume isn't at zero.
- If iPhone volume following is on, turn the volume up on the phone.
- Windows sometimes holds audio until you interact with the app. Clicking the speaker button once fixes it.

If none of that helps, please [open a bug report](https://github.com/Mahcks/MirrorSim/issues/new?template=bug-report.yml) and attach a diagnostics export from **Preferences > Support**. Look through it before you attach it, because it can include device names and file paths.

## Contributing

MirrorSim is built with Tauri 2, Rust, React, TypeScript and Tailwind CSS, around a bundled native AirPlay receiver. [CONTRIBUTING.md](CONTRIBUTING.md) covers local setup, the receiver runtime and release builds.

- Bugs: [bug report form](https://github.com/Mahcks/MirrorSim/issues/new?template=bug-report.yml)
- Ideas: [feature request form](https://github.com/Mahcks/MirrorSim/issues/new?template=feature-request.yml)
- Security issues: see [SECURITY.md](SECURITY.md) and please report them privately
- Release notes: [RELEASE_NOTES.md](RELEASE_NOTES.md)

## Credits

The bundled receiver is built from a fork of [AirPlayServer](https://github.com/xenos1337/AirPlayServer) by xenos1337. MirrorSim is the desktop app, UI, capture tools, diagnostics and packaging around it. Thanks also to [airplay2-win](https://github.com/fingergit/airplay2-win) by fingergit, and to the mDNS, FFmpeg and SDL2 projects the receiver depends on.

MirrorSim is [MIT licensed](LICENSE). The bundled receiver runtime has its own terms, which are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and `LICENSES/`.

Apple, AirPlay and iPhone are trademarks of Apple Inc. MirrorSim is an independent project and isn't affiliated with or endorsed by Apple.
