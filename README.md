# Glyphwave

Album covers as living ASCII art, moved by the music you are playing.

Glyphwave is a small native Windows app. It takes the cover of the current Spotify song, redraws it in thousands of characters, and lets the lines stream around the subject. Kicks push outward, bass makes the lines swell, and high notes make the light glitter.

**[Download the beta for Windows](https://github.com/IkariShinjiii/Glyphwave/releases/tag/v0.1.2)**: free, no account. It works, but some covers and details still need polish.

![A generated cover in Flow mode](docs/images/flow.png)

If you like it, a star here or a follow on [Instagram](https://www.instagram.com/__oddyseus__/) helps a lot.

- **No account and no login.** It reads what Windows already knows about the current song.
- **Offline.** It makes no network connections of its own.
- **No AI.** The subject, colors and movement come from ordinary image and sound analysis on your PC.
- **Nothing is recorded.** Sound is analyzed in memory and thrown away.

## What you need

- Windows 10 version 2004 or newer, or Windows 11
- The Spotify desktop app
- A graphics chip with Vulkan or DirectX 12; integrated graphics are fine

## Four ways to look at a song

| | |
|---|---|
| ![Flow](docs/images/flow.png) **Flow**: lines stream around the subject | ![Pulse](docs/images/pulse.png) **Pulse**: every kick sends out a ring |
| ![Vinyl](docs/images/vinyl.png) **Vinyl**: the cover turns as a record | ![Equalizer](docs/images/equalizer.png) **Equalizer**: 24 sound bands as columns made of the cover, mirrored left and right |

The pictures here use covers that Glyphwave generates itself, not real album art.

## Controls

The glass dock at the bottom has buttons for the song, the mode, the resolution and the settings.

| Key | Does |
|---|---|
| `Space` | Play or pause |
| `←` `→` | Previous or next song |
| `1` to `4`, `M` | Choose a mode, or go to the next one |
| `↑` `↓` | Smaller or larger characters |
| `Tab` | Settings |
| `F`, `F11` | Fullscreen |
| `Esc` | Close the settings, leave fullscreen, or quit |

![The settings panel](docs/images/settings.png)

Inside the settings, `Tab` moves between controls and the arrow keys change them. **Reduced motion** turns off pushes, flashes and turbulence.

The icon beside the clock can show and hide the window, keep it on top, turn on the live wallpaper, play, pause and skip songs, change the mode, open the settings, and quit. While the window is hidden or minimized, nothing is drawn.

## Live wallpaper

Glyphwave can move behind your desktop icons and be the wallpaper. Tick **Live wallpaper** in the menu of the icon beside the clock to turn it on, and untick it to get the window back. The settings have the same switch.

Clicks go to the desktop then, so use that menu for everything: play, pause, skip, change the mode, open the settings, or quit.

- Drawing pauses while a window covers the whole screen.
- It runs at 30 frames a second to go easy on the PC. The settings can raise that to 60.
- It covers the primary screen only.

## Good to know

- Glyphwave listens to Spotify alone if Windows allows it. Otherwise, or when Spotify isn't open, it hears everything the PC plays, calls included. The settings show which one it is. The picture only follows the sound while Spotify is playing. It also keeps listening while its window is hidden, but never saves any sound.
- A tempo is only shown once it is fairly certain. It can still be wrong, most often by a factor of two.
- Settings are kept in `%APPDATA%\Glyphwave\config\settings.toml`, and a log without song titles in `%LOCALAPPDATA%\Glyphwave\data\glyphwave.log`.
- **Flashing light:** Glyphwave limits how often its light can start, but that is not a medical guarantee, and changes between songs and modes have not been measured. If you are sensitive to flashing light, turn on reduced motion and avoid Pulse.

## Install

Get the installer from the [release page](https://github.com/IkariShinjiii/Glyphwave/releases/tag/v0.1.2) and run it. It installs for your Windows account only, without administrator rights, and removes itself from the Windows app settings. Uninstalling keeps your settings and the log unless you tick the box to delete them.

The installer isn't signed, so Windows SmartScreen may warn about it. To check that your file is the published one, compare the output of `Get-FileHash` in PowerShell with the SHA-256 in the release notes. If you trust it, choose **More info**, then **Run anyway**.

## Something doesn't work?

[Report it here](https://github.com/IkariShinjiii/Glyphwave/issues/new?template=bug.yml). It helps to know your Windows version and graphics chip.

## License

Glyphwave is free to use. Its code isn't public, and all rights are reserved: see the [license](LICENSE.txt). Please share the link to this page rather than the installer itself.

The libraries and the font inside, [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono), keep their own licenses, which are installed in the `licenses` folder.

Glyphwave is not affiliated with Spotify.
