# Fiducia

*Русская версия — [README.md](README.md)*

**For adults only (18+).** Fiducia lets adult partners who have agreed on a Dom / Sub relationship (TechDom) hand over
some control of one partner's computer or phone to the other.

- **Consent only.** Install Fiducia only on the device of a person who knows about it and wants it.
- **Not for children.** This is not parental control software.
- **Not for spying.** Fiducia doesn't hide: the Sub sees a tray icon or a permanent notification and a "What's on" list.
- **You can always leave.** The normal way out is the exit password set by the Dom. The app can also be uninstalled through
  Windows or Android: the limits are lifted, the data on the device is erased, and the Dom is notified if there is a connection.

## Download

The files are on the [latest release](../../releases/latest) page.

| File | Where to install |
|---|---|
| `FiduciaServerSetup-1.7.0.exe` | once, on a home computer that is almost always on |
| `FiduciaSetup-1.7.0.exe` | on every Dom and Sub computer |
| `Fiducia-1.6.0.apk` | on the Dom's and Sub's Android phones |
| `FiduciaKeyboard-1.6.0.apk` | on the Sub's phone: a keyboard for the speech modes in Discord |
| `censor-0.9.1.zip` | optional: the "Screen censor" add-on for the Sub's PC (test) |

**How to install:** [computer and server](docs/install.en.md) · [phone](docs/install-android.en.md)

You need Windows 10 or 11 (64-bit); for the phone, Android 8 or later. The interface is in English and Russian.

## What it does

- Chat: replies, reactions, photos, GIFs and videos.
- Wallpaper, a picture with a timer, pop-up messages, links.
- Blocking apps, sites, the screen and input for a set time; video and a hypno spiral over the screen.
- Speech modes in Discord.
- Statistics: how much time was spent in which programs.
- A screenshot of the Sub's screen — the Sub can forbid it in the settings.
- Rules for when the connection is lost (test).

## What the Dom sees

The chat, the online / away status, the list of programs and time spent in them, visited sites (the site name only, no
pages), screenshots if the Sub allows them, and attempts to get around the limits. Keystrokes and window contents are not
recorded.

## Data

The server is your own: there is no shared server and no accounts, and nothing is sent to the authors. Messages, commands and
files are encrypted on the devices. The server only sees who sent how much to whom and when.

## Read before installing

- **Windows and antivirus warnings.** The installers have no Windows code signature. The app can also block the keyboard and
  show windows on top of others, so an antivirus may object. Download the files only from here; their checksums are in
  `SHA256SUMS.txt`.
- **Don't open the server to the internet.** Updates are not signed: whoever takes over the server can install their own
  program on your computers. Outside home, use [Tailscale](docs/install.en.md#access-from-outside-home).
- **Don't install it on work computers** or anywhere a sudden screen or input lock would be dangerous.
- This is a hobby project, provided "as is", without warranty. Parts marked "test" have had little testing.

## Licences

You may download and use the files for free for personal purposes. Fiducia's source code is not published. The exceptions:

- **Fiducia Keyboard** is a modified [HeliBoard](https://github.com/HeliBorg/HeliBoard), GPL-3.0. Source:
  `FiduciaKeyboard-1.6.0-source.zip` in the release.
- **Screen censor** is AGPL-3.0. Source: `source.zip` inside `censor-0.9.1.zip`.

Third-party libraries and their licences: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
