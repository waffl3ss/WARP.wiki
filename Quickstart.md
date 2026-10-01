# Quickstart

WARP is a single Go binary for **authorized** wireless assessments conducted under a signed
Statement of Work. This gets you from a fresh box to captured material in a few minutes.

> **Scope is ESSID, and only ESSID.** WARP transmits only at networks whose name you put in
> `scope.txt`. Everything else is passive observation. Have your authorization in hand.

---

## 0. Prerequisites

- Linux (Debian/Ubuntu/Kali), amd64 or arm64.
- Root (the daemon reconfigures adapters; enumeration alone does not need it).
- One or more wireless adapters that support monitor mode + injection. One adapter is a working
  kit; a second buys simultaneity, not capability.
- Go 1.26+ **only to build** - the shipped binary has no runtime dependencies except `hostapd`
  (used for the rogue AP in Phase 2/3).

## 1. Build

```sh
git clone https://github.com/waffl3ss/warp && cd warp
make build            # -> ./bin/warp and ./bin/warpd
sudo make install     # optional: puts them in /usr/local/bin
```

Static, `CGO_ENABLED=0` - it runs on whatever is in the closet without matching a glibc version.

## 2. Write the scope file

`scope.txt` is a newline-delimited list of ESSIDs, transcribed by hand from the signed document:

```
Acme-Corp
Acme-Guest
Acme-IoT
```

Matching is case-insensitive and nothing else - no trimming, no Unicode normalisation. Any BSSID
broadcasting one of these names is authorized for active work; anything else is passive-only,
permanently.

## 3. Create the engagement

```sh
warp init ~/engagements/acme --scope ./scope.txt
```

This makes the engagement directory (database, capture folder, creds, certs, walkthroughs) and
copies the scope in. Generic names (Guest, attwifi, ...) are flagged and need an explicit
acknowledgment, recorded as evidence.

## 4. Start the daemon

```sh
sudo warpd --workspace ~/engagements/acme --reset-radios --web --web-no-tls
```

- The control socket defaults to `/run/warp.sock`, so `--socket` is only needed to override it.
- `--reset-radios` USB-resets the adapters first, clearing any wedged firmware state (common on
  mt76 parts between runs). Mid-engagement you can also reset one wedged card live from the Radios
  tab's **Reset** button (or `warp radios reset <radio>`, capture stopped) without restarting the
  daemon, and WARP self-heals from a transient USB drop by rebinding the card when it re-enumerates.
- `--web` serves the browser interface **on loopback only** (`127.0.0.1:8443`); the access token
  and a one-click URL print at startup, and are also written to `web-access.txt` in the engagement
  directory (0600) so you can grab them over SSH. Reach it over an SSH port-forward (below) - that
  is the recommended path. To bind a network-reachable address instead, pass **both** `--web-listen
  0.0.0.0:8443` and `--web-allow-remote`; binding non-loopback without the opt-in is refused,
  because the interface transmits. `--web-no-tls` is fine behind a port-forward.
- The daemon sets a default **regulatory domain** (US) so the 5/6 GHz bands are transmit-usable.
  Override with `--reg-domain <CC>` or later from the Radios tab.

The daemon keeps running independent of any client - if your SSH session drops, capture continues.

## 5. Drive it

Pick an interface. They are equivalent - same RPC surface underneath.

**Terminal dashboard** (primary on-site interface):

```sh
warp                  # opens the dashboard against the running daemon
```

See the [TUI Guide](TUI-Guide) for every key and command.

**Browser** (recommended default): open the URL printed at startup, or forward the port:

```sh
ssh -L 8443:127.0.0.1:8443 user@box     # then open http://127.0.0.1:8443
```

See the [Web Guide](Web-Guide).

**One-shot subcommands** (scriptable): every capability is also a `warp` subcommand, e.g.
`warp aps`, `warp psk <bssid>`, `warp hunt <bssid>`, `warp status`.

---

## A typical first pass

1. **Recon.** Capture is running from startup. Watch access points and clients populate
   (Access Points / Clients tabs, or `warp aps`).
2. **PMKID / handshakes.** On a scoped PSK network, solicit a PMKID (no client needed) - `s` on the
   AP, or `warp psk <bssid>`. If the AP won't volunteer one, deauth a client (`d`) to force a
   four-way handshake. In the browser a deauth opens a small dialog to set frames-per-burst and
   duration (defaults pre-filled, duration capped at 60s); on the console/CLI use `--count` and
   `--seconds`. Captured material lands in the **Credentials** tab and `pmkid.22000` /
   `handshakes.22000`.
3. **WPS.** On a WPS AP, run Pixie Dust - `P` on the AP, or `warp wps <bssid>`. If the nonces are
   weak it recovers the PIN offline and reads the passphrase from M7 (it stops at M7, never
   reconfigures the AP). The passphrase appears in the Credentials tab and `creds/wps-keys.txt`.
4. **Enterprise.** Clone a target's certificate (`C`), then stand up the rogue on the Evil Twin
   tab to capture MSCHAPv2 credentials (mode 5500) into `creds/`.
5. **Classify.** `c` (or the green Classify button) turns observations into findings - weak crypto,
   PMF posture, WPS exposure, WPA2/WPA3 transition downgrade, a PSK access point on an otherwise
   enterprise ESSID, and evil-twin candidates. A device you cannot account for can be flagged by hand
   as a **Potentially Rogue Device** (`m`, or the Mark Rogue Device button) - it marks that one BSSID,
   turns the name red, and adds a finding for you to attach manual evidence to.
6. **Walkthroughs.** Physically walking the site? Start one (`w`) so observations are tagged and a
   per-pass pcap + netxml + device roll are written. End it with `w` again. Starting a walkthrough
   brings capture up if it was idle and ending it puts the radios back the way they were (idle if
   they were idle, still capturing if you had recon running).
7. **Report.** `R` (or `warp report`) writes `report.md`. `warp export` regenerates the flat-file
   CSV projections at any time.

---

## Cracking happens elsewhere

WARP **does not run hashcat**. It writes self-contained, deduplicated hash files
(`pmkid.22000`, `handshakes.22000`, `creds/mschapv2.5500`) that you transfer to a separate rig. Use
`warp hashes --lines` to emit only in-scope lines for the deliverable.

## Teardown

Stop the daemon when you are done (`Ctrl-C` on it, or `sudo pkill -f warpd`). The engagement
directory is the record; nothing lives only in memory that matters to the deliverable.
