# Fiducia on the phone (Android)

*Русская версия — [install-android.md](install-android.md).*

Two apps from the release page — install both, Fiducia first:

| File | What it is |
|---|---|
| `Fiducia-<version>.apk` | Fiducia: the Dom or Sub role (chat, the Dom's commands, blocking, statistics) |
| `FiduciaKeyboard-<version>.apk` | "Fiducia Keyboard" — needed only by the Sub: gag, bimbo, censor and drone in Discord |

**Requirements:** Android 8 or later. Google Play isn't needed. The server is the same as for computers
([install.en.md](install.en.md)).

The app language follows the phone language (Russian or English); change it under "More" → "Language" (Dom) or
⋮ → Settings → "Language" (Sub). The keyboard name follows the phone language.

## Installation

1. Copy both files to the phone (or download them from the release page in the phone's browser) and open
   `Fiducia-<version>.apk`. Android asks to allow installs from this source (the browser or "Files") — allow it. Then
   open `FiduciaKeyboard-<version>.apk`.
2. Open Fiducia → "Sign in as Dom" or "Sign in as Sub" → profile → server address (as on the computers, e.g.
   `192.168.1.83:8443` or the Tailscale address) → Dom code or connection code.
3. **Sub:** ⋮ menu → **"Protection setup"** and turn on everything in the list:
   - "Draw over other apps", notifications, background activity;
   - "Accessibility: Fiducia". If Android says "Restricted setting" — Settings → Apps → Fiducia → ⋮ → "Allow restricted
     settings", then try again;
   - "Usage access", "Site filter (VPN)";
   - "Fiducia Keyboard": "Keyboard list" → enable it, then "Select" → "Fiducia Keyboard";
   - "Restore previous wallpaper" (optional, but turn it on **before** the Dom sends a wallpaper, otherwise the previous
     wallpaper isn't saved).

   While something is missing, the Sub's screen shows a "Set up protection" banner, and the Dom sees it too.

## Updating

Install the new version on top: open the new `.apk`; data and pairing are kept. There is no auto-update on the phone.
Both apps must be signed with **the same key** (as in the releases): the keyboard accepts the Dom's commands only from
a Fiducia with the same signature.

**Test builds (signed with the debug key) can't be updated in place** — Android reports "App not installed" or a
signature conflict. Uninstall both apps (the Sub first leaves the session with the exit password) and install again.

## Outside home and Tailscale

Android allows **only one VPN at a time**, and the Fiducia site filter is a VPN (only site address lookups go through
it). If Tailscale is on on the Sub's phone, Android turns the Fiducia filter off: site blocking and the list of visited
sites don't work on that phone, and the Dom sees a warning if the Sub has blocked sites. Everything else (chat,
commands, app blocking, the keyboard, statistics) works. If site blocking on the phone is needed outside home too, use
port forwarding instead of Tailscale on the phone ([install.en.md](install.en.md), "Access from outside home").
