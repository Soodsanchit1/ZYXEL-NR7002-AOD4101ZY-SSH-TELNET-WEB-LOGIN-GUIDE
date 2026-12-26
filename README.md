# ZYXEL NR7002 / AOD4101ZY — SSH & Telnet via the Web Login

A short, **hint-based** guide to getting a shell (SSH or Telnet) on the Zyxel
**NR7002 / AOD4101ZY** (F4101, MT6890 + Quectel RG500L-ARS) outdoor unit by
turning on the services the **stock vendor web UI already ships**.

No firmware flashing, no `mtd` writes, no backdoor binary — this only flips the
remote-management switches the vendor firmware exposes to a logged-in admin.

> **Educational use only.** Only do this on hardware you own. Changing an ODU
> can void its warranty. Do not touch a unit under an active carrier contract.

---

## The idea in one line

The stock firmware already contains SSH (dropbear) and Telnet servers plus the
CGI pages to enable them — you just have to **log into the web UI and flip the
remote-management toggle**, the same way the vendor UI would.

---

## 0. Before you start (hints)

- Put the PC on the ODU LAN: Ethernet `192.168.0.2/24`, gateway `192.168.0.1`.
- Have the **serial number from the label** (`AZYODC...`) handy — on stock
  firmware that serial **is** the web UI password for user `admin`.
- You only need a browser and, afterwards, any SSH/Telnet client.

---

## 1. Log into the vendor web UI

- Browse to `http://192.168.0.1/` and sign in as **`admin`**.
- Password hint: the **unit serial number** on stock firmware, unless it was
  changed.
- Implementation hint: the login page (`/cgi-bin/login.cgi`) hands you a
  one-time **SID** in a hidden field, and the browser posts
  `md5("<password>:<SID>")` rather than the raw password. A successful login
  drops a `COOKIE_SESSION_KEY` cookie — reuse that cookie for every call below.

---

## 2. Turn on SSH (the main path)

The vendor "Remote Management → SSH" page is the switch you want.

- Page hint: **`/cgi-bin/RemMagSSH.cgi`**.
- GET it first to read the existing form, then POST the **same hidden fields
  back** plus the three you actually care about:
  - `SSHAccessInterface = LAN`  *(use `LAN`, not `WAN` — keep it off the public side)*
  - `SSHservicePort = 22`
  - `RemMagSSH_H = 1`  *(the "this form was submitted" flag)*
- Send it as an AJAX-style POST (`X-Requested-With: XMLHttpRequest`) with your
  session cookie, then GET the page again and confirm `SSHAccessInterface`
  reads back `LAN`.
- Connect: `ssh admin@192.168.0.1`. On newer firmware this can land in a
  **restricted vendor shell** instead of a root shell — see the hints at the
  bottom.

---

## 3. Turn on Telnet (fallback / recovery path)

If SSH misbehaves, the stock Telnet service is the backup door.

- Page hint: **`/cgi-bin/RemMagTELNET.cgi`**.
- Same pattern: GET the form, preserve its hidden fields
  (`PageNum`, `Activate_H`, `Application_H`), then POST:
  - `RemMagTELNET_H = 1`
  - `TELNETAccessInterface = LAN`
  - `btntelnet1 = all` and `radioFlag = 1`  *(any LAN host, no IP restriction)*
  - `CommonActivateRDO = Yes`, `CommonDisActivateRDO = No`
  - leave the eight `txttelnetip1..8` slots at `0.0.0.0`
- Port hint: the vendor save JS **does not post** `TELNETservicePort`, so the
  console keeps its **default port** — don't force a port, just read back
  `TELNETAccessInterface = LAN` to confirm.
- Connect with any telnet client to `192.168.0.1` on the vendor console port.

---

## 4. Gotchas & hints

- **Auth lockout.** `/cgi-bin/login.cgi` exposes `id_Auth_Error` (ON/OFF) and
  `id_Auth_LockTime` (seconds). A failed web **or** SSH login turns the lock on
  for ~30 s; while it is active, SSH completes its key exchange but auth just
  stalls. Don't hammer it — each extra try can extend the lock. Wait it out.
- **Use LAN, never WAN.** Only expose these services on the LAN interface.
- **Restricted shell.** If SSH drops you into the vendor CLI rather than a root
  shell, that is expected on newer builds — escaping it is out of scope here.
- **Persistence.** Toggles set this way may not survive a factory reset; re-run
  the web steps if the unit is reset.

---

## 5. Quick manual recap

1. `http://192.168.0.1/` → log in as `admin` (serial = password).
2. Remote Management → **SSH** → interface **LAN**, port **22**, save.
3. (Optional) Remote Management → **Telnet** → interface **LAN**, save.
4. `ssh admin@192.168.0.1` (or telnet) from the PC on `192.168.0.2`.

---

*This guide covers only enabling SSH/Telnet through the stock web UI. Carrier
unlock, SIM switching, LuCI/theme, SMS and the rest are intentionally out of
scope.*
