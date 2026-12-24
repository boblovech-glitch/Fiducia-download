# Installing Fiducia

*Русская версия — [install.md](install.md).*

Fiducia has two parts:

- **Server** — installed once on a home computer that is almost always on. It only relays encrypted messages between
  devices and cannot read anything.
- **Client** — the Fiducia app on every Dom and Sub computer.

You need two files from the release page:

| File | Where to install |
|---|---|
| `FiduciaServerSetup-<version>.exe` | once, on the home server computer |
| `FiduciaSetup-<version>.exe` | on every Dom and Sub computer (on the server too, if someone uses Fiducia there) |
| `Fiducia-<version>.apk`, `FiduciaKeyboard-<version>.apk` | on the Dom's and Sub's Android phones — see [install-android.en.md](install-android.en.md) |

**Requirements:** Windows 10 or 11, 64-bit. Administrator rights only during installation. Nothing else (.NET etc.)
needs to be installed — everything is inside the installers.

> **Windows warning.** The installers have no code signature, so Windows may show "Windows protected your PC".
> Click **"More info" → "Run anyway"**.

## Language

Fiducia speaks English and Russian. A new installation uses the Windows (or Android) language: Russian, Ukrainian,
Belarusian or Kazakh → Russian, anything else → English. To change it:

- **PC:** gear icon → "Language" → System default / Русский / English, then "Restart now".
- **Phone:** Dom — "More" → "Language"; Sub — ⋮ menu → Settings → "Language".
- **Server control window:** the RU/EN button in the window title (also sets the language of the server's event log).

Installations that existed before version 1.5.0 stay in Russian until you switch. Notifications composed by the other
side (for example "The Dom turned on…") arrive in the sender's language.

---

## 1. Server

1. Run `FiduciaServerSetup-<version>.exe` on the home computer and complete the setup.
   - The server runs as the Windows service "Fiducia Server": it starts with Windows, even if nobody signs in.
   - The installer opens port **8443** in Windows Firewall.
2. At the end of the setup the **Fiducia Server control window** opens. Later you can open it with the "Fiducia
   Server" shortcut in the Start menu or on the desktop. The window shows:
   - the **server state** and a **"Turn on" / "Turn off"** button (Windows asks for administrator permission);
   - the **server address**, e.g. `192.168.1.83:8443`, with a "Copy" button. Enter it on every device. The first
     address in the list usually works;
   - the **certificate fingerprint**, so you can check that a device connected to your server;
   - **clients** on the network, **data traffic** (current speed and total), **connection stability** (ping and drops
     in the last hour) and the list of Dom and Sub devices with their versions;
   - the **"Event log"** button — a console with all server events: connections and disconnections, device pairing,
     Dom code sign-ins, errors;
   - the **"Client updates"** section (see below).

   You can close the window: the server keeps running as a service.
3. **Reserve the address for the computer.** A home address like `192.168.x.x` is assigned by the router and may
   change after a reboot. In the router settings find "Address reservation" / "DHCP reservation" / "Static IP" and
   reserve the address for this computer.
4. **The computer must not sleep.** Settings → System → Power → "When plugged in, put my device to sleep after" →
   "Never". While the server is off or asleep, devices can't exchange messages. Commands and messages are not lost:
   they are delivered when the server is back.
5. If a third-party antivirus with its own firewall is installed, allow incoming connections on port 8443 there.

> **If the Sub's devices leave home** (a laptop on a trip), read [Access from outside home](#access-from-outside-home)
> **before** connecting devices. The server address on a device can be changed only after leaving the session.

---

## 2. Dom client

1. Run `FiduciaSetup-<version>.exe` on the Dom's computer. You can keep or clear the desktop icon. Fiducia starts
   when you sign in to Windows and runs in the tray (the icon near the clock).
2. After installation the Fiducia window opens. Click **"Sign in as Dom"**.
3. Create a profile: nick (the Sub will see it), optionally an avatar, status and description. Click **"Next"**.
4. In the **"Server"** field enter the address from the server control window (e.g. `192.168.1.83:8443`). Click
   **"Test"**: "The server responds" and a fingerprint should appear. It must match the fingerprint in the server
   control window.
5. Choose **"New session"**: enter this device's name and an **exit password**. Without this password the Sub can't
   leave the session. The server never learns the password. Click **"Create session"**.
6. A **connection code** appears (like `K7P2Q-9F3M-TA8D-W2RX`). It is entered on the Sub's devices. You can always see
   it in the settings: gear at the bottom right → "Connection code".

---

## 3. Sub client

1. Run `FiduciaSetup-<version>.exe` on the Sub's computer.
2. In the Fiducia window click **"Sign in as Sub"**, create a profile, click **"Next"**.
3. Enter the **server address**, the **connection code** from the Dom and the device name. Click **"Connect"**.
4. The "Waiting for the Dom to approve" screen appears. You can close the window: the connection completes by itself.
5. **Dom:** the Fiducia window shows the request "\"…\" is connecting". Click **"Allow"** and choose:
   - **"New Sub"** — the first device of this Sub;
   - **"Another device of Sub \"Nick\""** — a second computer of the same Sub: the devices share one chat, and the Dom's
     commands go to all of them.
6. **Write down the Dom code.** After the first Sub device connects, the Dom sees the **Dom code** (like
   `RD7K2P-4F9M-QX3T-8HJA-ZC6N-W2RX`). It lets you sign in as the Dom on another computer or after reinstalling
   Windows. Keep it safe and don't tell it to the Sub. If you lose the code and all Dom devices, the session can't be
   managed anymore. You can always see the code under the gear → "Dom code".

The Sub always sees that Fiducia is running: the tray icon, the "What's on" button with the list of restrictions, and
the chat with the Dom.

---

## 4. Another Dom device

Install the client → **"Sign in as Dom"** → profile → server address → **"I have a Dom code"** → enter the Dom code and
the device name → **"Sign in"**. The chat, history and settings are loaded from the server. Dom devices are listed under
the gear → "Dom devices", where you can also disconnect a foreign device.

---

## Client updates

New versions are installed only on the server — Dom and Sub computers update themselves; nobody has to click anything.

- **Easiest:** run the new server installer (`FiduciaServerSetup-<version>.exe`) on the server. It updates the server
  and publishes the new client version itself.
- **Clients only:** server control window → "Client updates" → **"Publish new version…"** and choose
  `FiduciaSetup-<version>.exe`. 
- **Once by hand:** versions 1.4.2–1.6.0 won't install the update to 1.7.0 from the server (they expect a signature file that no
  longer exists). Run `FiduciaSetup-1.7.0.exe` on such a computer over the old version — the session and settings are kept.
  After that updates are automatic again.

Connected computers update within a few minutes, the rest when they connect. The device list shows for each one: "up
to date", "waiting for update", "updating…" or "will update when it connects".
- **"Update clients automatically"** — clear it and devices stop receiving the published version.
- **"Update now"** — offer the update to all connected devices right away.
- **"Remove from server"** — delete the published version; devices stay on their versions.
- **Without the server (bad connection):** download `FiduciaSetup-<version>.exe` to the computer → in Fiducia the gear →
  "Update" → **"Update from file…"** → choose the file. Fiducia closes and opens again by itself, the session is kept.
  The button exists in versions newer than 1.6.0; an older version can be updated by simply running the installer — the
  session is kept as well.
- Android phones are updated manually. A version lower than the installed one is never installed.

## The "Screen censor" add-on (test)

It is large (about 220 MB), so it is installed separately, only on the Sub's PC. Fiducia 1.6.0 is needed on the server and on
both sides.

1. Download `censor-<version>.zip` from the release page to the server.
2. Server control window → "Client updates" → **"Publish new version…"** → choose `censor-<version>.zip`.
3. On the Dom's side: "Add-ons" (the puzzle piece on the right) → "Screen censor" → **"Install on the Sub's PC"**, then choose
   what to cover and how, and turn it on.

**Without the server (bad connection):** download this file right to the Sub's PC → in the Sub's Fiducia the
gear → "Update" → "Screen censor" → **"Install from file…"** → choose `censor-<version>.zip`. The button exists in versions newer
than 1.6.0. Then go to step 3, but there is nothing to install: the Dom just chooses the settings and turns it on.

"Black hero skin · Deadlock" needs no separate installation: it is already in the client.

---

## Access from outside home

An address like `192.168.x.x` works only on the home network (same router, same Wi-Fi). If a Sub device leaves home,
it needs an address that works everywhere. Choose it **before** connecting devices: the address on a device can be
changed only after leaving the session.

1. **Tailscale (easiest and safest).** A free app that joins your devices into a private network over the internet.
   No router ports need to be opened.
   - Install Tailscale (tailscale.com) on the server computer and on all Dom and Sub devices, and sign in to the same
     Tailscale account.
   - In the Tailscale app look up the server computer's address: it looks like `100.x.y.z`. The Fiducia server address
     is `100.x.y.z:8443`. Use it on all devices, at home too.
   - This address is also shown in the server control window (marked "Tailscale").
   - **Sub's phone:** while Tailscale is on, the Fiducia site filter doesn't work (Android allows only one VPN) — see
     [install-android.en.md](install-android.en.md).
2. **Port forwarding on the router.** Forward external port 8443 to the server computer (port 8443) and set up DDNS (a
   free name like `myhome.ddns.net`, usually in the router settings). The server address is `myhome.ddns.net:8443`.

   Note that the server is then visible from the internet. Updates are not signed, so whoever takes over the server can
   install their own program on the Dom's and Sub's computers. Tailscale is safer: the server isn't visible from the
   internet at all.

---

## Leaving and uninstalling

- **Sub leaves:** in the Fiducia window — "Leave session" (in the window title) and the exit password. All restrictions
  are removed, Fiducia data on the device is destroyed, and the Dom is notified.
- **Unpair a Sub device (Dom):** gear → "Unpair". The same happens on the device as when the Sub leaves.
- **Dom signs out on one device:** gear → "Sign out on this device". Sub devices stay connected.
- **Uninstall the client:** Settings → Apps → Fiducia → Uninstall. The Dom gets the notification "Fiducia is being
  uninstalled from the Sub's device", restrictions are removed, data (including the protected picture) is destroyed.
- **Uninstall the server:** Settings → Apps → Fiducia Server → Uninstall. Server data stays in
  `C:\ProgramData\OpekaServer`. Delete it manually if you no longer need it. Clients don't work without a server.

---

## Server backup

All server data is in `C:\ProgramData\OpekaServer`: the database, encrypted chat files and the **server certificate**.
Clients remember the certificate and won't work with a server that has a different one. If the server moves to another
computer or Windows is reinstalled:

1. Stop the "Fiducia Server" service (Start → "Services" → Fiducia Server → Stop) and copy the
   `C:\ProgramData\OpekaServer` folder.
2. On the new computer install the server, stop the service, put the folder back and start the service again.
3. If the new computer has a different address, devices have to leave the session and sign in with the new address.

---

## Troubleshooting

- **"Can't connect to the server":**
  - the server computer is on and not asleep;
  - the device is on the same network as the server (or in Tailscale);
  - the address includes the port `:8443`;
  - the service is running: Start → "Services" → "Fiducia Server" → "Running";
  - a third-party antivirus firewall isn't blocking port 8443.
- **A message that the server certificate has changed.** The device connects to the wrong server, or the server was
  reinstalled without the `C:\ProgramData\OpekaServer` folder. Check the address. If the server really is new, devices
  have to leave the session and connect again.
- **A Sub device is "offline" for a long time.** Fiducia on it is closed or the computer is off. The Fiducia service
  restarts the app if it was closed and tells the Dom.
- **The Sub has administrator rights.** An administrator can technically stop Fiducia or bypass blocks. In that case
  Fiducia restores its settings where it can and tells the Dom.
