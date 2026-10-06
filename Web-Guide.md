# The Browser Interface (Web)

The browser interface is the recommended default way to drive an engagement - a laptop beside the
rack is often the most convenient console. It is a full client, not a read-only view: it starts and
stops capture, solicits, deauthenticates, hunts, classifies, runs the rogue AP, and exports.

It ships no third-party frontend - hand-written HTML/CSS/JS embedded in the binary, no CDN, no
build step - so it works on a closet box with no route to the internet.

## Opening it

Start the daemon with `--web`. It prints an access token and a one-click URL at startup. It binds
**loopback only** (`127.0.0.1:8443`), so `--web` on its own is reachable only from the box - reach
it over an SSH port-forward:

```sh
ssh -L 8443:127.0.0.1:8443 user@box
# then open the printed URL, or http://127.0.0.1:8443 and paste the token
```

To bind a network-reachable address instead, pass **both** the address and the opt-in:
`--web-listen 0.0.0.0:8443 --web-allow-remote`. Binding a non-loopback address without
`--web-allow-remote` is refused - the interface transmits, so exposing it is a deliberate act. The
control socket defaults to `/run/warp.sock`; `--socket` is only needed to override it.

The token is required (this interface transmits), the session lasts 12 hours, and the **lock**
button at the top right ends the browser session without touching the daemon. The URL, token and
listen address are also written to **`web-access.txt`** in the engagement directory (0600) each run,
so you can retrieve them over SSH without having watched the console at startup.

## The layout

- **Top bar:** the WARP wordmark, the capture pill (CAPTURING / IDLE) with a start/stop toggle,
  one line per adapter (interface, role, channel, bands, a capture-activity sparkline and frame
  count), an **in scope** on/off switch, and the lock button at the far right. The in-scope switch
  (a red/green slider, the same control as the per-adapter toggles on the Radios tab) sits
  immediately left of the lock and is engagement-wide: it narrows the Access points, Clients,
  Findings and Credentials tabs to the networks the SoW covers all at once, and it is the same
  setting as each tab's own "in scope only" checkbox, so flipping it anywhere flips it everywhere.
  Off (red) by default - nothing is hidden until you ask; on (green) shows only the SoW scope.
- **Banners** slide in under the top bar for a live hunt, an open walkthrough, and a running
  evil-twin session. The hunt banner carries the live signal, a warmer/colder trend, the peak hold,
  a sparkline and the locked channel/radio, and a **speaker toggle on the far right**: an audible
  cue (like the CLI's `--audible`) that beeps faster as the signal strengthens, so you can walk a
  device down by ear. It is muted by default and per-viewer - click the speaker to turn it on; it
  makes sound only in your browser and transmits nothing.
- **Tabs:** Overview, Access points, Clients, Credentials, Findings, Jobs, Radios, Evil twin, Log.
- **Footer:** a permanent status bar - the running counters (APs, clients, findings, PMKID,
  handshakes, WPS keys, evil-twin captures, jobs, disk) on the left, the build and attribution on
  the right.

## Tabs

| Tab | What it does |
|-----|--------------|
| **Overview** | Engagement summary, capability check, the walkthrough log (expand a pass for its BSSID/ESSID roll), and the engagement action buttons (Classify, Karma responder test, Export CSV, Write report, **Export JSON (in scope)** / **(all)**, Start walkthrough). The JSON export is a machine-readable report in two sections - a BSSID-to-ESSID map (every ESSID with the BSSIDs broadcasting it, each BSSID carrying its parsed `encryption_detail` packet output for import, and what was captured for the network) and a findings list grouped by finding (each finding's title, its evidence, and the assets it affects; a finding with no packet-level evidence carries a replaceable placeholder token instead of an empty field) - carrying no secret material. All the export buttons **both save into the engagement directory and download a copy** (the download named for the engagement so files from different engagements do not collide): Export CSV downloads the projections as one zip (built in memory, never saved), Write Report downloads `report.md`, Export JSON downloads `report-in-scope.json` / `report.json` |
| **Access points** | Sortable/filterable table. Select a row for its detail pane, where the actions live: Solicit PMKID / "Downgrade & solicit PMKID" on a transition BSS, Deauth all clients, Hunt, WPS, Decloak. Any deauthentication (all-clients or a single client, here or on the Clients tab) opens a small options dialog to set frames-per-burst and duration, pre-filled with the defaults (8 and 20s) so it is one click if you do not need to change them; the duration is capped at 60s. **Exclude** removes the whole network name from scope (active work stops, findings become out-of-scope context); an out-of-scope network offers **Add to scope** to put it back. **Mark Rogue Device** flags this one BSSID (not the whole ESSID) as a potential rogue: the name turns red, an evidence-tier finding is added whose evidence points at manual evidence you supply, and the button flips to **Unmark Rogue Device**. It is an operator judgement, transmits nothing, and is offered on any access point in scope or not. **Encryption Packet** pops up the parsed beacon encryption detail for that network (tshark-style: privacy, WPA version, cipher suites, AKMs, 802.11w, WPS) with Copy/Close |
| **Clients** | Client stations, live signal, what they probed for; deauth or hunt a single device. An **in scope only** toggle (shared with the top-bar toggle) narrows to clients associated to, or probing for, a scoped network |
| **Credentials** | The deliverable: PSK material (22000), enterprise MSCHAPv2 hashes (5500), enterprise cleartext passwords (TTLS-PAP/GTC, no cracking), and WPS recovered keys. A **Result/Type** column marks each enterprise capture CLEARTEXT vs MSCHAPv2. An **in scope only** toggle (shared with the top-bar toggle) narrows the material to scoped networks. A PMKID or handshake overheard from a WPA-Enterprise (802.1X) network is filed in its own **802.1X captures - not crackable** table, kept as evidence but out of the PSK material headed for the rig and never announced as a win in the tray (its key comes from the RADIUS exchange, not a passphrase - the crackable enterprise credential is the MSCHAPv2 5500). Everything is written to disk as it lands: `creds/mschapv2.5500`, `creds/cleartext.txt`, and a human-readable `creds/credentials.txt` summary rewritten on every capture (and reloaded on restart) so it survives the live log scrolling away |
| **Findings** | Grouped by finding, with affected assets and rationale; the green **Classify / Re-classify** button drives it. Findings are produced for every observed network (in scope or not); the **in scope only** toggle narrows both the findings and the unclassified list to networks the SoW covers (off by default). Exposures sit at the top; **Controls - passed** (correct configurations and tests the network passed) are shown apart from them, in green. Each finding is a collapsible section (its open state is remembered across the background poll, so it does not snap shut on you), with a collapsible **Evidence** block. The block opens with a one-line **what to look at** pointer tying the finding to the field it rests on (for a WPA2/WPA3 transition BSS, "the AKM list advertises SAE alongside PSK: a transition BSS, the WPA2 side is downgrade-attackable"), then the detail chosen by finding type: a recovered hidden name shows the cloaking (empty SSID element, the recovered name), a karma/evil-twin finding shows the observed device record, and an encryption finding shows the parsed beacon in plain tshark-style output for one representative in-scope asset (privacy, WPA version, cipher suites, AKMs, 802.11w, WPS, channel, timing). Below it are a Copy button and the `tshark` one-liner to pull the same detail from the pcap by hand - or, when no beacon record is joined, a note saying so and the command. Findings and their Evidence remember their open state across the poll. Unclassified devices are listed as a BSSID/network table |
| **Jobs** | Background attacks with live state; a running hunt shows what it is tracking |
| **Radios** | A **Regulatory domain** control (country dropdown + Apply), a **System state** panel (rfkill / NetworkManager / wpa_supplicant, with per-check Fix buttons), and a card per adapter with channel controls, capabilities and on/off switch. Each card's **injection** line carries a one-line explanation: `verified` (a test frame looped back), `inconclusive` (the driver took the frames but did not loop them back - common on mt76, **not a failure**, transmitting proceeds), `failed` (the driver rejected the frame - active work is not offered on it), `untested`. Two identical mt76x2u cards reading `verified` and `inconclusive` is normal and does not mean one is broken - only `failed` blocks work. A USB adapter card also has a **Reset** button that USB power-cycles the card live to clear a wedged (mt76 "did not associate") state and rebinds it without restarting warpd. It is enabled only when nothing holds the radio - capture stopped and no jobs running - and greyed out otherwise |
| **Evil twin** | A **Target** picker (a dropdown of the scoped WPA-Enterprise networks plus one focused panel) so a site with dozens of enterprise BSSIDs stays readable. The panel has a second dropdown to pick **which observed BSSID** the rogue clones its certificate from and wears as its MAC (defaults to the strongest; the list only offers addresses WARP discovered for that name, and the daemon refuses any it has not seen), whether a certificate is ready, and Clone/Start. The **certificate library** (clone, generate, import, delete, a green **use** button to select which cert the rogue presents, and a **details** toggle per cert that shows subject, issuer, SHA-256, SANs, validity and key). While running, the view shows the **presented certificate in full** (so you can see exactly what was cloned, and what a refusing client checked), RADIUS activity as cards (**running for** timer, requests, challenges, **associations**, captured, cert rejections - a rejection is a *pass* for a correctly-configured client), and a resizable **Live output** console (EAPHammer-style) that streams the rogue AP's events tagged ASSOC / CRED / CERT / REJECT - drag it to size for a screenshot (the console is cached, so resizing survives the background refresh). The red running banner across the top of every tab also carries a live **timer** just left of the Stop button. A captured-credentials table shows each supplicant's identity, method, a **Type** column (CLEARTEXT / MSCHAPv2), and the value |
| **Log** | The event stream, with **Copy whole log** and **Download log**. Opening it replays the recent backlog, so a tab connecting during a quiet stretch still shows the log so far rather than an empty pane |

## Notes

- **Timestamps** are shown in your local time, with the date - engagements can run more than a day.
- **Selections and dropdowns survive the poll:** the page refuses to rebuild the body while you
  have text selected or a form control focused, so copying a BSSID or picking a country is safe.
- **Everything maps to the same RPC** as the terminal dashboard and the subcommands - see the
  [TUI Guide](TUI-Guide) for the keyboard equivalents.
- **Findings are written to the engagement directory too**, regenerated as recon runs:
  `findings.csv` holds every finding; `findings-in-scope.csv` holds only findings on a scoped
  network - usually the one that goes to reporting, since the out-of-scope rows are noise on most
  engagements.
- **Each capture is its own file.** Starting capture opens a fresh timestamped
  `captures/capture-<UTC>.pcapng`; stopping closes it and writes a matching `.netxml` beside it.
  Each walkthrough gets its own pcap and `.netxml` too, and a live `networks.netxml` (the Kismet
  view of the current inventory) is regenerated alongside the CSVs.
