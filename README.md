<div align="center">

# vrmusic

**vr_hv1's Music Player, in the terminal: synced lyrics in every language, YouTube and music videos,**
**and the music on your phone while the terminal is the remote control.**

[![Latest release](https://img.shields.io/github/v/release/CodingTort/vr_hv1-music-player-TUI-VERSION?label=release)](https://github.com/CodingTort/vr_hv1-music-player-TUI-VERSION/releases/latest)
[![Platforms: Linux, Windows, macOS](https://img.shields.io/badge/platform-Linux%20%7C%20Windows%20%7C%20macOS-blue.svg)](#install)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](#source-and-license)

![vrmusic in a wide terminal: the library, the songs, and synced lyrics with furigana and romaji; album art and visualiser below](screenshots/terminal.png)

</div>

`vrmusic` is the terminal edition of [vr_hv1's Music Player](https://github.com/CodingTort/vr_hv1-music-player). It
opens the same library, playlists and settings as the desktop app, and both may be open at the same time. It works in
any terminal with 24-bit colour, on a screen of any size, and over SSH.

## Contents

- [What it does](#what-it-does)
- [Install](#install)
- [Start](#start)
- [Listen on your phone](#listen-on-your-phone)
- [Keys](#keys)
- [Troubleshooting](#troubleshooting)
- [Settings and data](#settings-and-data)
- [Privacy](#privacy)
- [Source and license](#source-and-license)

## What it does

**Playing**
- **Any song from YouTube** (`y`): play it at once, or add it to your music. Links to songs, playlists and albums work
  too. `M` plays songs like this one, and `A` shows everything an artist released.
- **A shuffle that is one**: every song once, artists spread out, and what you heard lately comes later.
- **No gaps** between songs, or let them flow into each other; all songs equally loud; an equaliser, speed, and a
  **sleep timer** (`z`). It carries on with the queue, the song and the second it was closed at.
- **Music videos** (`v`), drawn in the terminal in place of the album art.

**Lyrics, in any language**
- **Synced**: the line being sung lights up. Scroll freely, and they follow the song again 10 seconds after you stop.
- **How it is pronounced** (`j`): romaji, pinyin, romaja, and a line for Russian, Greek, Arabic, Hindi and many others.
  `G` puts furigana above the kanji, or pinyin above the characters.
- **What it means** (`g`): a translation into more than 100 languages.
- **Wrong ones, or none?** `K` lets you choose others, or paste your own. Off by a second? `[` and `]`, or `S` on the line
  that is being sung.

**Your library**
- Songs, artists, albums, genres, liked, recently and most played, playlists, **mixes of your own songs** that are new
  every day, and a search that forgives typos and missing accents.
- **Your listening** (`H`): how long, which songs and which artists, for the last 7 or 30 days, this year or all time.
- **Playlists from Spotify, Apple Music, YouTube Music, Deezer and others** (`i`): songs you have are linked, the others
  wait in the playlist (`W`).
- **Deleted songs** (`X`) can be brought back for 3 days.

**On every screen**
- Album art, a visualiser, your colour theme, mouse and touch. On a narrow screen it shows one pane at a time, and `t`
  gives a now-playing view with big album art.

![The now-playing view: big album art, and lyrics with furigana and romaji](screenshots/now-playing.png)

![Your listening, in the terminal: hours, days, and the most played songs and artists](screenshots/listening.png)

## Install

**Linux, only the terminal player**: get `vrmusic-…-linux.tar.gz` from the
[latest release](https://github.com/CodingTort/vr_hv1-music-player-TUI-VERSION/releases/latest) (`x86_64` for PCs,
`aarch64` for ARM computers such as a Raspberry Pi with a 64-bit system). It runs on systems from 2020 on (glibc 2.31)
and needs only the ALSA library, which nearly every system has.

```bash
tar xzf vrmusic-*-linux.tar.gz
cd vrmusic-*-linux
./install.sh                 # installs vrmusic and vrmusic-tui to ~/.local/bin
```

`./install.sh --uninstall` removes them. Make sure `~/.local/bin` is on your `PATH`.

**Together with the desktop app**, from the
[main release](https://github.com/CodingTort/vr_hv1-music-player/releases/latest):

| System | How to start the terminal player |
|---|---|
| **Windows** 10 and 11 (installer or zip) | **vr_hv1's Music Player (terminal)** in the Start menu, or `vrmusic.exe`. Windows Terminal looks best. |
| **macOS** (`.dmg`) | `"/Applications/vr_hv1's Music Player.app/Contents/MacOS/vrmusic-tui"` |
| **Debian, Ubuntu, Fedora, openSUSE, Arch** (packages) | `vrmusic` |

**From source** (Rust 1.89+): `make install` in the
[main repository](https://github.com/CodingTort/vr_hv1-music-player#building-it-yourself) builds and installs both.

**Optional extras**

| For | What |
|---|---|
| Music that keeps playing when SSH disconnects | `tmux` |
| Listening on your phone without an SSH tunnel | [Tailscale](https://tailscale.com/download), on the computer and the phone |
| YouTube | nothing: the player offers to fetch yt-dlp, FFmpeg and Deno the first time, or uses those of your system |
| Japanese, Chinese and Korean text | a terminal font with those characters, such as `noto-fonts-cjk` |

Dictionaries for furigana, romaji and pinyin come by themselves with the first song that needs them. kakasi and MeCab
aren't needed any more.

## Start

```bash
vrmusic
```

It opens the player inside a tmux session called `music` (or goes back to it if it's already running), so the music keeps
playing when your SSH connection drops. Without tmux it just runs the player. `vrmusic --phone` starts with the music on
your phone.

Your music is read from the `Music` folder. Press `?` for all keys.

## Listen on your phone

<p align="center"><img src="screenshots/phone.png" width="560" alt="Two phones playing the same song: vrmusic in an SSH app, and the page it plays through, with synced lyrics"></p>

1. **Once:** install [Tailscale](https://tailscale.com/download) on the computer and the phone, signed in to the same
   account.
2. Run **`vrmusic`** and press **`o`**. Point the phone's camera at the picture, or open the address beside it and type
   the 6-digit code.
3. Tap **▶** once (phones don't start sound on their own). The music plays there, with lyrics and the lock screen's
   buttons, and the terminal stays the remote control. `o` brings it back to the computer at the same second.
4. To keep it: tap **Share › Add to Home Screen** in Safari, or **Add to Home screen** in Android's browser.

With an SSH app on the phone (such as Termius or Blink Shell), both can be the same device, as in the picture.

**The whole library on the phone.** Press **`O`** instead, and the same address opens the player's phone app: search,
playlists, lyrics, YouTube, songs kept on the phone for the road, and a remote control. To have it ready whenever the
player runs, switch on **Open to your phone from the start** in the settings (`,`).

**Without Tailscale**, use an SSH tunnel: connect with `ssh -L 8337:127.0.0.1:8337 you@computer` (in Termius: *Port
Forwarding*, local, 8337 → 127.0.0.1:8337), then open `http://localhost:8337`. iPhones close the tunnel soon after you
leave the SSH app, so Tailscale works better there. Or switch on **Phone in the home network too** in the settings; the
music then goes through your Wi-Fi unencrypted, so do that only at home.

## Keys

| Key | Action | | Key | Action |
|---|---|---|---|---|
| `Space` | play / pause | | `k` / `K` | lyrics / choose others, or paste some |
| `n` / `p` | next / previous | | `j` / `g` | pronunciation / translation |
| `←` / `→` | seek (`Shift`: 30 s) | | `G` | furigana, or pinyin above the line |
| `+` / `-` | volume | | `[` / `]`, `0` | lyrics earlier / later, reset |
| `s` / `r` | shuffle / repeat | | `S` | the selected line is being sung now |
| `Enter` | play / open | | `c` / `a` / `d` | new playlist / add / remove song |
| `Esc` | back, clear search | | `R` / `D` | rename / delete playlist |
| `/` | search | | `Shift+↑` / `↓` | move a playlist, or a song in one |
| `u` / `U` | add to the queue / play next | | `x` / `i` | save / open a playlist file |
| `M` | songs like this one | | `W` | songs a playlist still waits for |
| `N` | don't play this song | | `b` / `I` | to / from the Discord bot |
| `A` | all releases of the artist | | `y` | YouTube: play or add |
| `H` | your listening | | `e` / `X` | edit tags / delete |
| `z` | sleep timer | | `o` / `O` | play through the phone / phone app |
| `v` / `B` | video / visualiser | | `,` | settings |
| `Tab`, `1` `2` `3` | switch pane | | `F5` | look for new songs |
| `t` / `l` | now playing / like | | `?` / `q` | all keys / quit |

Mouse and touch: tap to select, double-tap to play, scroll, tap the progress bar to seek, tap a lyric line to jump to it.

**Coming from 1.4?** Some keys have moved: `v` is the video now (the visualiser is `B`), `g` the translation (furigana is
`G`), and `j` switches the pronunciation of every language, not only of Japanese and Korean.

## Troubleshooting

| What you see | What to do |
|---|---|
| The phone can't find the address | Use the number address the dialog shows under the name (`100.x.y.z`), or check that Tailscale is on in the phone. |
| “That code has expired” | Press `O` for a new code. Codes last 10 minutes and allow 5 tries. |
| “This needs the player's key” | You opened an old link: open the short address and type the code instead. |
| No sound on the phone | Tap ▶ on the page once, and turn up the phone's volume while the page is playing. |
| The terminal froze after switching apps | iOS suspended the SSH app. Reconnect and run `vrmusic`: the player was still running in tmux. |
| Strange characters instead of Japanese | Use a terminal font that includes Japanese characters. |
| macOS says “Apple could not verify…” | The programs aren't signed. Choose **Done** (not *Move to Trash*) and run this once; it takes away the mark that the app was downloaded: `xattr -dr com.apple.quarantine "/Applications/vr_hv1's Music Player.app"` |
| macOS asks whether the terminal may use the microphone | It does that when your headphones are a microphone too. The player never listens: choose **Don't Allow**, and the music plays all the same. |
| The keyboard's media keys do nothing on Windows or a Mac | There they only reach programs with a window of their own. Use `Space`, `n` and `p`, or the desktop app. On Linux they work. |
| The album art looks like coloured blocks | Your terminal lacks 24-bit colour; most terminals (and Termius, Blink) have it. |
| “YouTube is refusing this computer for now” | It does that after very many requests, or with a VPN. It passes by itself, usually within hours; your own songs go on playing. |

## Settings and data

`vrmusic` shares its library, playlists, likes, lyrics and settings with the desktop app. Press `,` for the theme, the
sound, the phone and the rest. Everything is also in a file, which the
[main README](https://github.com/CodingTort/vr_hv1-music-player#settings-file) describes:

| | Linux | Windows | macOS |
|---|---|---|---|
| Settings, playlists, likes | `~/.config/lavanda` | `%APPDATA%\lavanda` | `~/Library/Application Support/lavanda` |

## Privacy

There is no account, no advertising and no tracking. Lyrics are looked up on lrclib.net, albums and genres in Apple's
public music catalogue, and what you search, play or add from YouTube goes to YouTube; each lookup can be switched off.
The [main README](https://github.com/CodingTort/vr_hv1-music-player#privacy) lists every connection.

The phone reaches the player only at its Tailscale address and, if you turn that on, in your home network, and only with
the key in the picture or the code shown in your terminal.

## Source and license

The source code is in [vr_hv1-music-player](https://github.com/CodingTort/vr_hv1-music-player) (`src/tui/`), under the MIT
license; it builds on [lavanda](https://github.com/sheep-farm/lavanda) by Flavio de Vasconcellos. Report bugs and ideas in
[its issues](https://github.com/CodingTort/vr_hv1-music-player/issues).
