# MediaBlocker

A Linux system tray app, written in Rust, that stops the PC from going to sleep while media is playing.

![KDE Power Management showing sleep and screen locking blocked because media is playing](public/images/app_blocking_screensaver.png)

> A personal tool built to learn Rust, tested only on my setup (EndeavourOS with KDE Plasma).

## The problem

My PC went to sleep while media was playing. After switching from Windows to Linux, I noticed that some applications,
such as games, told KDE's power management not to sleep:

![KDE Power Management showing a game blocking sleep and screen locking](public/images/game_blocking_screensaver.png)

Spotify, VLC and YouTube tabs did not, so the screen went dark and the PC eventually slept while they were playing.
MediaBlocker makes that request on their behalf.

## How it works

MediaBlocker talks to the desktop over the D-Bus session bus:

1. It finds media players by looking for bus names that start with `org.mpris.MediaPlayer2`
   ([MPRIS](https://specifications.freedesktop.org/mpris-spec/latest/)).
2. It listens for `NameOwnerChanged` signals to notice players appearing and disappearing, and for each player's
   `PropertiesChanged` signals to notice playback changes. It reacts to these signals instead of polling.
3. After a change, it reads each player's `PlaybackStatus`.
4. If any player is playing, it calls `Inhibit` on `org.freedesktop.ScreenSaver`. When none is, it calls `UnInhibit`.

The D-Bus monitoring runs on a background thread, with one async task watching the list of players and another watching
playback. The tray menu runs on the main thread, and they communicate over channels.

| Path                                  | Responsibility                                    |
|---------------------------------------|---------------------------------------------------|
| `src/main.rs`                         | Start-up, logging, tray icon and UI event loop    |
| `src/app/application.rs`              | Shared state and start-up of the monitor tasks    |
| `src/app/monitor/media_monitor.rs`    | Detects players being added or removed            |
| `src/app/monitor/playback_monitor.rs` | Reacts to player, playback and tray events        |
| `src/app/media_player.rs`             | D-Bus queries against media players               |
| `src/app/screensaver.rs`              | Inhibit and uninhibit state                       |
| `src/ui/system_tray.rs`               | Builder for the tray menu                         |

## Tray icon and menu

| Icon                                                                     | Meaning                                  |
|--------------------------------------------------------------------------|------------------------------------------|
| <img src="public/tray_icons/active.png" alt="green cup" width="48">      | Green: media is playing, sleep is blocked |
| <img src="public/tray_icons/inactive.png" alt="orange cup" width="48">   | Orange: idle, the PC can sleep as normal |
| <img src="public/tray_icons/blocked.png" alt="red cup" width="48">       | Red: the blocker is switched off         |

The menu has a **Blocker Enabled** checkbox and **Quit**. It also lists **Open Logs**, which is not implemented yet.

## Requirements

- Linux with a D-Bus session, a system tray and a service providing `org.freedesktop.ScreenSaver`. Only KDE Plasma has
  been tested.
- A Rust toolchain that supports the 2024 edition (1.85 or newer).
- GTK 3, libxdo and an AppIndicator library. On Arch-based systems:

  ```sh
  sudo pacman -S --needed base-devel pkgconf rustup gtk3 xdotool libayatana-appindicator
  rustup default stable
  ```

## Build and run

```sh
git clone https://github.com/Ethan-Dankiw/MediaBlocker.git
cd MediaBlocker
make
```

`make` builds a release binary and runs it. The steps can also be run separately:

| Command              | What it does                                                        |
|----------------------|---------------------------------------------------------------------|
| `make build-release` | Builds `target/release/MediaBlocker`                                |
| `make run`           | Runs the built binary                                               |
| `make clean`         | Removes build output                                                |
| `make flamegraph`    | Profiles the app (needs `cargo-flamegraph` and `perf` to be set up) |

The binary loads its tray icons from the source directory it was built in, so keep the repository where it is after
building.

Warnings and errors are written to `~/.local/share/mediablocker/media_blocker.log`, which is overwritten on each start.

## What I learned

This was my first Rust project, and it taught me how to work with D-Bus and the system tray.

- **D-Bus:** finding media players through their MPRIS bus names, reacting to signals instead of polling, and calling
  `org.freedesktop.ScreenSaver` to block and unblock sleep.
- **System tray:** building the menu, handling its clicks in an event loop, and updating the icon when a background
  thread reports a change.

## Credits

- Coffee cup icon: [Unicons](https://github.com/Iconscout/unicons/blob/master/svg/line/coffee.svg)
