# The Terminal Dashboard (TUI)

WARP's terminal dashboard is the primary on-site interface. It is a thin client: the daemon
(`warpd`) owns the radios, the jobs and the scope gate, and the dashboard just talks to it over the
control socket. Detaching the dashboard stops nothing.

Launch it against a running daemon:

```sh
warp                 # no arguments opens the dashboard
warp console         # the same thing, spelled out
```

Everything the dashboard does maps onto the same RPC surface the one-shot subcommands and the web
interface use, so nothing here is TUI-only.

---

## Layout

```
 WARP   CAPTURING   wlan0 recon ...   wlan1 survey ...        <- header: state + radios
 88 APs  69 clients  12 findings  ...  walkthrough: none      <- counters + walkthrough line
 [ live hunt banner / walkthrough banner appear here ]
 Overview  Access Points  Clients  Credentials  Findings  ...  <- tabs
 +-----------------------------------+---------------------+
 |  the current tab's table          |   detail for the    |
 |                                   |   selected row      |
 +-----------------------------------+---------------------+
 command output / log scrollback
```

The **detail pane** on the right shows everything about the row under the cursor. Press `v` to hide
it for a wider table.

---

## Tabs

Press a number to jump straight to a tab, or `tab` / `shift+tab` to cycle.

| Key | Tab | What it shows |
|----:|-----|---------------|
| `1` | **Overview** | Engagement summary: counts, capabilities, disk, scope |
| `2` | **Access Points** | Every observed AP: BSSID, network, band, channel, live signal, security, PMF, clients, scope, last-seen |
| `3` | **Clients** | Observed client stations, what they are associated to, what they have probed for |
| `4` | **Credentials** | The deliverable: PMKID/handshake hashes (22000), enterprise credentials (5500), and WPS-recovered keys |
| `5` | **Findings** | Conclusions grouped by name, with the affected assets and the rationale |
| `6` | **Jobs** | Background jobs (attacks) with live state |
| `7` | **Radios** | Adapters, their capabilities, roles, channel plan, regulatory domain |
| `8` | **Evil Twin** | The certificate library and the rogue-AP controls |
| `9` | **Log** | Event stream |

---

## Global keys (any tab)

| Key | Action |
|----:|--------|
| `1`-`9` | Switch tab |
| `tab` / `shift+tab` | Next / previous tab |
| `↑` `↓` | Move the cursor |
| `enter` | Print full detail for the selected row into the Log tab |
| `v` | Hide/show the detail pane (wider listing) |
| `o` / `O` | Sort by the next column / reverse the sort |
| `p` | Pause the display (capture keeps running) |
| `y` | Print the current tab as plain text, to select and copy |
| `r` | Start / stop recon |
| `c` | Re-run rogue classification |
| `w` | Start a walkthrough (or, if one is open, end it) |
| `e` | Regenerate the CSV projections |
| `R` | Write the engagement report (`report.md`) |
| `H` | Stop every hunt |
| `:` | Open the command prompt (with completion over discovered BSSIDs/MACs) |
| `?` | Show the key help |
| `q` | Detach the dashboard (stops nothing; the daemon keeps running) |

## Access Points tab - per-row keys

Point at an access point and press:

| Key | Action |
|----:|--------|
| `s` | Solicit a PMKID (associate and read M1; on a WPA2/WPA3 transition BSS this is the downgrade) |
| `d` | Deauthenticate every client on it (provokes a handshake) |
| `u` | Decloak - recover a hidden network's name |
| `P` | WPS Pixie Dust - one exchange, PIN recovered offline, passphrase read from M7 |
| `C` | Clone the RADIUS certificate of an enterprise network |
| `S` | Start the evil twin wearing this specific enterprise BSSID (choose which observed AP to mirror) |
| `a` | Add this network's name to scope |
| `x` | Exclude (veto) this BSSID from active work |
| `m` | Mark / unmark this BSSID as a potential rogue (this BSSID only, not the whole ESSID; turns the name red) |
| `h` | Hunt it (direction-find) |

## Clients tab - per-row keys

| Key | Action |
|----:|--------|
| `d` | Deauthenticate this client from the AP it is on (the most targeted form) |
| `h` | Hunt this device |

## Radios tab - per-row keys

| Key | Action |
|----:|--------|
| `l` | Pin this adapter to a channel instead of sweeping |
| `U` | Hand it back to the channel plan |
| `t` | Switch this adapter off (release it for another tool) / back on |

Each adapter's `injection` line carries a one-line explanation. `inconclusive` reads as "not a
failure - the driver took the frames but none looped back, common on mt76; transmitting proceeds",
so two identical mt76x2u cards coming up `verified` and `inconclusive` is expected, not a fault.
Only `failed` blocks active work.

To USB-reset a wedged adapter live, stop capture and run `radios reset <radio>` from the command
prompt (`:`). It power-cycles the one card and rebinds it without restarting warpd.

## Evil Twin tab - keys

| Key | Action |
|----:|--------|
| `↑` `↓` | Move through the certificate library |
| `enter` | Use the certificate under the cursor |
| `g` | Generate a certificate from fields you type |
| `S` / `X` | Start / stop the rogue access point (here `S` wears the strongest observed BSSID; use `S` on the Access Points tab to pick a specific one) |

The running view shows how long the rogue has been up, which certificate is on the air (source,
subject, issuer, SHA-256), the RADIUS counters, and which BSSID it is wearing. A PMKID or handshake
overheard from a WPA-Enterprise network is marked `802.1X / not crackable` on the Credentials tab -
kept as evidence, but its key comes from the RADIUS exchange, not a passphrase.

## Jobs tab - keys

| Key | Action |
|----:|--------|
| `k` | Kill the selected job |

## Hunt (any tab, on a selected device)

| Key | Action |
|----:|--------|
| `h` | Hunt the selected device, or stop hunting it |
| `H` | Stop every hunt |

While a hunt is live the banner shows the locked channel and radio, the live RSSI, a
warmer/colder/steady trend, a sparkline, and the packet rate - walk the signal to its source.

---

## The command prompt (`:`)

Press `:` for a command line with tab-completion. Every command maps to the same RPC the
subcommands use, so anything here can also be scripted with `warp <command>` from a shell.

| Command | Does |
|---------|------|
| `help` | List commands |
| `recon start|stop|status` | Control the capture engine |
| `aps [essid]` | List access points (optionally filtered by network) |
| `stations` (alias `clients`) | List client devices |
| `scope list|confirm <bssid>|reject <bssid>|acknowledge <essid>|add <essid>|remove <essid>` | Inspect and edit scope (`add`/`remove` widen or narrow it, persisted to `scope.txt`) |
| `walkthrough [name|end|list|delete <id>|rename <id> <name>|split <id> <ts> [name]|devices <id>]` | Manage walkthroughs |
| `localize <bssid|mac>` (alias `locate`) | Rank where a device was heard loudest |
| `psk <bssid> [--deauth <station>] [--count <frames>] [--seconds <dur>]` | Solicit a PMKID, or deauthenticate to force a handshake; `--count`/`--seconds` size the campaign (duration capped at 60s) |
| `rogue classify|list|karma-test` | Population clustering, classification, and the karma responder test |
| `hunt <bssid|mac>` | Direction-find a device |
| `jobs` / `kill <job-id>` | List background jobs / cancel one |
| `radios [list|assignments|lock <radio> <ch>|unlock [radio]|regdomain [cc]|channels <radio> [1,6,11] [no5ghz] [random]]` | Inspect and control adapters |
| `precheck [fix <check>]` | Check the host is ready to capture (rfkill, NetworkManager, wpa_supplicant), and fix issues |
| `certs list|delete <essid> <id>|import <essid> <cert.pem> <key.pem>` | Manage the certificate library |
| `export` | Regenerate the flat-file projections |
| `report [json [all]]` | Write `report.md`; `report json` writes the machine-readable `report.json` + `report-in-scope.json` (no secrets). The `R` key writes `report.md` |
| `status` | Show the full daemon status |
| `clear` | Clear the scrollback |
| `exit` / `quit` | Leave the console (the engagement keeps running) |

---

## Notes

- **The daemon owns the radios.** Quitting the dashboard (`q`) or losing the SSH session does not
  stop capture or any running attack; reattach with `warp` any time.
- **Nothing is TUI-only.** Every capability here is also a `warp` subcommand and a route in the web
  interface. See the [Web Guide](Web-Guide) for the browser equivalent.
- **The regulatory domain** is shown at the top of `radios` and set to a sensible default at
  startup. If the upper bands read as receive-only, set your country: `radios regdomain US`.
