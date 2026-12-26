# ZYXEL NR7002 / AOD4101ZY — SSH & Telnet via the Web Login

A focused guide to getting a shell (SSH or Telnet) on the Zyxel
**NR7002 / AOD4101ZY** (F4101, MT6890 + Quectel RG500L-ARS) outdoor unit by
turning on the services the **stock vendor web UI already ships**.

No firmware flashing, no `mtd` writes, no backdoor binary — this only flips the
remote-management switches the vendor firmware exposes to a logged-in admin.

> **Educational use only.** Only do this on hardware you own. Changing an ODU
> can void its warranty. Do not touch a unit under an active carrier contract.

---

## Overview

```
web login (MD5 + SID)  ->  POST RemMagSSH.cgi (enable SSH :22)
                       ->  POST RemMagTELNET.cgi (enable telnet)  ->  connect
```

The stock firmware already contains SSH (dropbear) and Telnet servers plus the
CGI pages to enable them — you log into the web UI and submit the vendor
remote-management forms yourself.

---

## 0. Before you start

- Put the PC on the ODU LAN: Ethernet `192.168.0.2/24`, gateway `192.168.0.1`.
- Have the **serial number from the label** (`AZYODC...`) — on stock firmware
  that serial **is** the web UI password for user `admin`.
- You need only a browser (manual route) or any HTTP client (scripted route),
  then an SSH/Telnet client.

---

## 1. Log into the vendor web UI

The login is an MD5 challenge, not a plain password post:

1. `GET /cgi-bin/login.cgi` and read the one-time **SID** from the hidden field
   `id_SID_Reference` (`value="..."`).
2. Compute `LoginPasswordValue = md5("<password>:<SID>")` (hex).
3. `POST /cgi-bin/login.cgi` (as an AJAX request —
   header `X-Requested-With: XMLHttpRequest`) with:

   ```
   submitValue=2
   LoginAccountValue=admin
   LoginPasswordValue=<md5 hash from step 2>
   LoginSidValue=<SID>
   AURL=login.cgi
   ```

4. A successful login drops a **`COOKIE_SESSION_KEY`** cookie. Keep that cookie
   (same session) for every call below.

Password hint: on stock firmware it's the **unit serial number** unless it was
changed.

---

## 2. Enable SSH (the main path)

The vendor "Remote Management → SSH" page is the switch:

1. `GET /cgi-bin/RemMagSSH.cgi` and parse the `RemMagSSH` form — you must
   **resend every existing hidden field** back, or the save is rejected.
2. `POST /cgi-bin/RemMagSSH.cgi` (AJAX, with your session cookie) with those
   fields **plus**:

   ```
   SSHAccessInterface=LAN      (use LAN, never WAN — keep it off the public side)
   SSHservicePort=22
   RemMagSSH_H=1               (the "this form was submitted" flag)
   ```

3. `GET /cgi-bin/RemMagSSH.cgi` again and confirm `SSHAccessInterface` reads
   back `LAN`.
4. Connect: `ssh admin@192.168.0.1`. On newer firmware this can land in a
   **restricted vendor shell** instead of a root shell (see §4).

---

## 3. Enable Telnet (fallback / recovery path)

Same pattern against the Telnet page:

1. `GET /cgi-bin/RemMagTELNET.cgi` and keep its hidden fields
   (`PageNum`, `Activate_H`, `Application_H`).
2. `POST /cgi-bin/RemMagTELNET.cgi` (AJAX, session cookie) with:

   ```
   RemMagTELNET_H=1
   PageNum=<preserved, default 7>
   Activate_H=<preserved>
   Application_H=<preserved>
   TELNETAccessInterface=LAN
   btntelnet1=all
   radioFlag=1                 (any LAN host, no IP range restriction)
   CommonActivateRDO=Yes
   CommonDisActivateRDO=No
   txttelnetip1 .. txttelnetip8 = 0.0.0.0
   ```

   **Do not post `TELNETservicePort`** — the vendor save JS omits it, so the
   console keeps its default port. Just read back `TELNETAccessInterface=LAN`
   to confirm.
3. Connect with any telnet client to `192.168.0.1` on the vendor console port.

---

## 4. Gotchas

- **Auth lockout.** `/cgi-bin/login.cgi` exposes `id_Auth_Error` (ON/OFF) and
  `id_Auth_LockTime` (seconds). A failed web **or** SSH login turns the lock on
  for ~30 s; while it's active, SSH completes key exchange but auth just stalls.
  Don't hammer it — each extra try can extend the lock. Wait it out.
- **Resend hidden fields.** Both `RemMagSSH.cgi` and `RemMagTELNET.cgi` reject a
  save that drops their existing hidden inputs — GET first, merge, then POST.
- **Use LAN, never WAN.** Only expose these services on the LAN interface.
- **Restricted shell.** If SSH drops you into the vendor CLI rather than a root
  shell, that's expected on newer builds; escaping it is out of scope here.
- **Persistence.** Toggles set this way may not survive a factory reset; re-run
  the web steps if the unit is reset.

---

## 5. Manual recap (browser only)

1. `http://192.168.0.1/` → log in as `admin` (serial = password).
2. Remote Management → **SSH** → interface **LAN**, port **22**, save.
3. (Optional) Remote Management → **Telnet** → interface **LAN**, save.
4. `ssh admin@192.168.0.1` (or telnet) from the PC on `192.168.0.2`.

---

*Scope: this document stops at getting a shell. Everything past the login —
carrier unlock, SIM handling, LuCI/theme work, SMS and other tweaks — lives
elsewhere and is deliberately left out here.*
