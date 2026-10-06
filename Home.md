# WARP - Wireless Assessment & Rogue Platform

Internal tooling for **authorized** wireless security assessments conducted under signed Statements
of Work. A single Go binary (daemon + thin clients) that consolidates the airodump-ng ->
cap2hccapx -> hashcat pipeline, enterprise EAP work, and site survey - with no Python, no
aircrack-ng, no hcxtools, no eaphammer at runtime.

> WARP transmits only at networks whose ESSID is in your `scope.txt`. Everything else is passive
> observation. Use it only with written authorization.

## Start here

- **[Quickstart](Quickstart)** - build, scope, init, run, and a typical first pass.
- **[TUI Guide](TUI-Guide)** - the terminal dashboard: every key and command.
- **[Web Guide](Web-Guide)** - the browser interface, tab by tab.
- **[Creating this Wiki](Creating-the-GitHub-Wiki)** - how these pages get published to GitHub.

## Three interfaces, one surface

Everything is a client of the same RPC surface the daemon exposes:

- **Terminal dashboard** (`warp`) - the primary on-site interface.
- **Browser** (`warpd --web`) - the recommended default; a laptop by the rack.
- **Subcommands** (`warp aps`, `warp psk <bssid>`, ...) - scriptable one-shots.

Nothing is exclusive to any one of them.

## What it does

- Recon and fingerprinting; live signal, PMF posture, security classification.
- PMKID solicitation and four-way handshake capture -> native hashcat 22000.
- WPS Pixie Dust -> offline PIN recovery -> WPA passphrase read from M7 (never reconfigures the AP).
- WPA2/WPA3 transition-mode downgrade.
- Enterprise: certificate harvesting, mimic generation, a Go RADIUS/EAP server (PEAP-MSCHAPv2,
  EAP-TTLS with PAP and MSCHAPv2 inner methods, automatic GTC downgrade) -> mode 5500 hashes, or
  cleartext credentials from TTLS-PAP and GTC.
- Rogue clustering and evil-twin candidate detection; karma responder detection; a
  PSK-on-an-enterprise-name check; and operator-marked **Potentially Rogue Device** flagging.
- Findings on every observed network, filed by scope (an "in scope only" view and a separate
  `findings-in-scope.csv`), with passes recorded as controls rather than exposures, and each
  finding carrying its evidence by type (never a cipher dump where it does not belong).
- Site survey, walkthroughs (per-pass pcap + device roll), and direction-finding (hunt mode).
- Report export and continuously-regenerated CSV projections.

## What it does not do

- **It does not crack.** WARP writes self-contained hash files; cracking happens on a separate rig.
- **It does not beacon unscoped networks, karma-respond, or online-brute WPS.** Those are hard
  architectural constraints, not flags.
