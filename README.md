# hypr-stock-ubuntu

This is a guide for setting up [Hyprland](https://hypr.land/) on
[Ubuntu](https://ubuntu.com/) 26.04 LTS, made with the following goals:

- Stock-native: Use only packages from the stock Ubuntu repos
- Non-invasive: Coexist with the already installed desktop environment
- Inspectable: Small config files and scripts
- Low surface area: Configs only in your homedir with minimal exceptions
- [Omarchy](https://omarchy.org/) hotkeys: Use a subset of the hotkeys from
  Omarchy with few exceptions

This guide aims to make it trivial to try out Hyprland on Ubuntu without
disrupting your existing setup. And since the included config and scripts are
small, it should be easy to see how it works and further customize it.

Other ways to get Hyprland running on Ubuntu worth considering:

| Approach                                                | Package Source             | Coexistence with stock setup | Relative Footprint |
| :------------------------------------------------------ | :------------------------- | :--------------------------- | :----------------- |
| [JaKooLit](https://github.com/JaKooLit/Ubuntu-Hyprland) | PPAs + GitHub releases     | ❌ Severe breakage risk      | Large              |
| Community PPAs\*                                        | PPAs                       | ⚠️ Moderate risk             | Varies             |
| Source compile                                          | Built yourself             | ⚠️ Library collision risk    | Large\*\*          |
| Nix on Ubuntu                                           | Nix flake / built yourself | ✅ No risk                   | Large              |
| **hypr-stock-ubuntu**                                   | Stock Ubuntu               | ✅ No risk                   | Small              |

_\*Not needed with Ubuntu 26.04, but included for historical comparison._

_\*\*Large if you include the footprint for running the build._

If you really like Hyprland and want to use it in a first-class sort of way, I
recommend trying out [Omarchy](https://omarchy.org/), although I think this
setup is good enough for me to use for the long term.

## Quick Start

Install the packages:

```sh
sudo apt update && sudo apt install hyprland hypridle hyprlock hyprpaper hyprpolkitagent hyprpicker waybar wofi swayosd foot wlsunset jq fonts-font-awesome brightnessctl playerctl wl-clipboard cliphist mako-notifier
```

Disable globally enabled `systemd` services since they will be managed by the
Hyprland session service (started in `hyprland.conf`) **and** so they will not
start in a GNOME session:

```sh
sudo systemctl --global disable hypridle.service hyprpaper.service hyprpolkitagent.service waybar.service mako.service
```

Download and extract the latest **hypr-stock-ubuntu** dotfiles release:

```sh
wget https://github.com/jpwoodbu/hypr-stock-ubuntu/releases/latest/download/hypr-stock-ubuntu-dotfiles.tgz
tar -xzf hypr-stock-ubuntu-dotfiles.tgz
```

Copy the files into their canonical paths:

```sh
cd dotfiles
mkdir -p ~/.local/bin
mkdir -p ~/.config/systemd/user
cp -i bin/* ~/.local/bin
cp -ir foot hypr waybar wofi ~/.config
cp -ir systemd/user/* ~/.config/systemd/user
```

Here are the few changes needed under `/etc`:

- In `/etc/xdg/swayosd/backend.toml` set `ignore_caps_lock_key = true` since
  caps lock is rebound to be an additional `SUPER` key in my `hyprland.conf`.
- In `/etc/systemd/logind.conf` set `HoldoffTimeoutSec=0s`. This will not
  interfere with GNOME (KDE not tested) as GNOME takes over this functionality
  from `systemd` completely. Without this change, your Hyprland session will not
  suspend or **lock** if you close the lid on the machine within 30s of a wake,
  reboot, or power on.

Reload `systemd-logind`:

```sh
sudo systemctl reload systemd-logind
```

Have `systemd` pickup the new user units:

```sh
systemctl --user daemon-reload
```

Logout and log back in, choosing the Hyprland session option from the gear icon
in the bottom right. The first thing you should do when logging in is try the
`SUPER + K` hotkey (i.e. `WINDOWS + K`) to bring up the list of keybindings.

## Packages and how each one is used

| Package              | Description                                                                                                                                                                                                |
| :------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `hyprland`           | The compositor; the star of the show.                                                                                                                                                                      |
| `hypridle`           | Manages timers for when to dim the screen, lock the session, and suspend the machine when the user is idle. It also talks with `systemd` to make sure the session is locked when the machine is suspended. |
| `hyprlock`           | Screen-lock app. It locks the session and displays an authentication prompt to unlock it.                                                                                                                  |
| `hyprpaper`          | Manages the background wallpaper.                                                                                                                                                                          |
| `hyprpolkitagent`    | Shows an authentication pop-up dialog box when root privilege is needed.                                                                                                                                   |
| `hyprpicker`         | Used with keybinding for copying pixel hex colors.                                                                                                                                                         |
| `waybar`             | Displays a status bar across the top of the screen.                                                                                                                                                        |
| `wofi`               | Displays menus for things like launching applications.                                                                                                                                                     |
| `swayosd`            | Shows an on-screen-display for things like brightness and volume.                                                                                                                                          |
| `foot`               | Terminal program which works well with Hyprland; e.g. no title bar.                                                                                                                                        |
| `wlsunset`           | Changes the color temperature of the display; i.e. a night light.                                                                                                                                          |
| `jq`                 | Parses the output from Hyprland tools inside some of the included scripts.                                                                                                                                 |
| `fonts-font-awesome` | Provides icons for Waybar and the system menu.                                                                                                                                                             |
| `brightnessctl`      | Used with keybindings to control display brightness.                                                                                                                                                       |
| `playerctl`          | Used with keybindings to control media playback.                                                                                                                                                           |
| `wl-clipboard`       | Wayland clipboard CLI. Used with the screenshot keybinding.                                                                                                                                                |
| `cliphist`           | Clipboard manager. Used with the clipboard history keybinding.                                                                                                                                             |
| `mako-notifier`      | Lightweight Wayland notification daemon.                                                                                                                                                                   |

## Scripts and how each one is used

| Script                 | Description                                                                                        |
| :--------------------- | :------------------------------------------------------------------------------------------------- |
| `hyprland-keybinds`    | Shows a dynamic menu of keybindings based on the running Hyprland config.                          |
| `hyprland-end-session` | Tries to gracefully shutdown session processes in the right order on logout, reboot, and shutdown. |
| `hyprland-window-pop`  | Manages the logic of popping out windows (`SUPER + O`).                                            |
| `nightlightctl`        | Controls the blue light filter. Used by the Waybar and in a keybinding.                            |
| `system-menu`          | Shows a menu of actions like lock, suspend, reboot, etc.                                           |

## Extras

### Making Chrome "installed" web apps look better

If you don't want to see a title bar in your installed web apps, go into
`~/.local/share/applications`, find the `.desktop` file for the installed web
app and on the `Exec` line, add the `--app="<URL>"` flag to the command line.
For example, if you installed Discord, run `grep -il discord *` to find the
right file, open it, and add `--app="https://discord.com/app"`.

### Google Calendar integration

Clicking on the clock in the status bar will try to open Google Calendar by
running `gtk-launch google-calendar.desktop`. That works for me because I
clicked the button in Chrome to install Google Calendar while having it loaded
in a browser tab. I then went into `~/.local/share/applications` and renamed the
`.desktop` file Chrome created to `google-calendar.desktop`.

## Screenshots

Windows with borders with the active window highlighted

![Windows with borders](screenshots/windows_with_borders.png)

Windows without borders

![Windows without borders](screenshots/windows_without_borders.png)

Application launcher

![Application launcher](screenshots/app_launcher.png)

Keybindings search

![Keybindings search](screenshots/keybindings.png)

An empty workspace

![Empty workspace](screenshots/empty_workspace.png)

## Known Issues

### No Bluetooth controls from the Waybar

Using the GNOME control center to manage things like WiFi and audio is
functional, if clunky, but the Bluetooth controls from the GNOME control center
do not work when in a Hyprland session.

### Fingerprint unlock contention with pam_fprintd

The included `hyprlock.conf` file enables native fingerprint scanning. On
Ubuntu, the stock `/etc/pam.d/hyprlock` configuration delegates to `login`,
which pulls in `common-auth`. When `fprintd` is installed, `pam-auth-update`
places `pam_fprintd.so` at the top of `common-auth`.

This causes both `hyprlock`'s native D-Bus integration and the PAM stack to
compete for the fingerprint reader simultaneously. Especially across
suspend/resume cycles, this contention can cause fingerprint reader claim
failures, making the fingerprint prompt on the lock screen not appear and
delaying password authentication behind PAM's fingerprint timeout.

To avoid this contention, configure `/etc/pam.d/hyprlock` to handle password
authentication directly without invoking `pam_fprintd`:

```pam
# hyprlock's native `fprintd` integration handles fingerprint unlock in parallel
# with this stack, so `pam_fprintd` is intentionally omitted to avoid both
# clients contending for the fingerprint reader. The rest mirrors the `auth`
# stack that the stock `auth include login` pulled in via `common-auth`.

auth    optional                        pam_faildelay.so delay=3000000
auth    [success=2 default=ignore]      pam_unix.so nullok
auth    [success=1 default=ignore]      pam_sss.so use_first_pass
auth    requisite                       pam_deny.so
auth    required                        pam_permit.so
```

## FAQ

- [Why Hyprland?](#why-hyprland)
- [Why not just run Omarchy?](#why-not-just-run-omarchy)
- [Why is it important to coexist with other desktop environments?](#why-is-it-important-to-coexist-with-other-desktop-environments)
- [Why use Omarchy hotkeys?](#why-use-omarchy-hotkeys)
- [Why is $x Omarchy hotkey missing?](#why-is-x-omarchy-hotkey-missing)
- [Why not use Universal Wayland Session Manager?](#why-not-use-universal-wayland-session-manager)
- [Why are you opening the GNOME control center from the Waybar?](#why-are-you-opening-the-gnome-control-center-from-the-waybar)

### Why Hyprland?

I got a taste of Hyprland when trying out [Omarchy](https://omarchy.org/) and
really enjoyed it.

### Why not just run Omarchy?

I've been a long-time Debian and Ubuntu user and I wasn't ready to switch just
yet. And while I like the vast of majority of the Omarchy setup, there were a
few things I didn't want to bring over to my system.

### Why is it important to coexist with other desktop environments?

I like GNOME. I might end up going back to GNOME eventually (although the more I
use Hyprland the less likely that seems). I want to be able to switch back and
forth between Hyprland and GNOME sessions and I expect others, also new to
Hyprland, may want that too.

### Why use Omarchy hotkeys?

I think their [hotkeys](https://omarchy.org/manual/hotkeys/) are
well-thought-out. Since I might end up eventually switching to Omarchy, it makes
sense to stick to (a subset of) their hotkeys with a few exceptions. Hotkeys I
likely won't import include:

- **Application launchers**: Omarchy uses `Super + Shift + $x` for its
  application launchers which pushes other things I care about more to
  `Super + Ctrl` and I find `Super + Shift` a lot more comfortable. The
  terminal, browser, and file manager hotkeys are set up, and that's all I need
  for now considering how quick the app launcher and search are.
- **Anything which adds more dependencies or heavy scripts**: To try to keep
  this repo inspectable, I'm not likely to import heavier functionality that
  either requires big scripts or applications (e.g. dictation, OCR).

### Why not use Universal Wayland Session Manager?

When I tried to integrate the `uwsm` package, it interfered too much with the
existing GNOME setup. IMO, fixing that would have required some inelegant
systemd configuration to conditionally start certain services only when using
Hyprland.

It also didn't fully address the problem I was hoping it would: graceful logout.
Calling `uwsm stop` alone doesn't give applications enough time (e.g. Chrome)
before the Wayland socket drops. A dedicated logout script was still necessary.
This is something GNOME has issues with too, at least for Chrome.

### Why are you opening the GNOME control center from the Waybar?

It was easy and functional aside from the Bluetooth controls, which I don't
usually need. A _Quick Controls_ style widget like GNOME has would be neat, but
I've not yet looked into it.
