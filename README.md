# Ligolo Tunnel Command Builder

### 🔗 [Open the live tool](https://mr-tomr.github.io/ligolo-command-builder/)

A single-file, client-side HTML tool for learning and practicing **Ligolo-ng** tunnel setup. Enter your lab's operator/pivot details and it generates the full, ordered command sequence — proxy, agent, TUN interface, routes, tunnel start, verification, example tool usage, and cleanup — plus a plain-English "steps taken" narrative you can download and drop straight into a lab report.

No build step, no dependencies, no server. It's one HTML file with inline CSS/JS that runs entirely in the browser.

> **Heads up:** clicking the `index.html` link from the GitHub file browser (github.com) will **not** run the page — GitHub only shows HTML files as source code, it doesn't execute them. Use the live link above (GitHub Pages), or download the file and open it locally.

## Enabling GitHub Pages (already done for this repo)

Pages is deployed from `main` / root, and the repo's **Website** link (top of the repo page) points at the live URL above. If you fork this repo, re-enable it under **Settings → Pages → Deploy from a branch → `main` → `/ (root)`** — because the file is named `index.html`, the resulting `https://<username>.github.io/<repo>/` URL loads it directly with no filename needed.

## Running it without GitHub Pages

Just download `index.html` and open it in any modern browser (double-click it, or drag it into a browser window). Everything runs client-side — nothing is sent to a server, and no internet connection is required after the page loads.

## What it does

1. **Collects your lab topology** — operator OS, pivot OS, operator IP, Ligolo proxy port, pivot IP, pivot's internal IP, remote network(s) in CIDR, a validation target/port, certificate mode (self-signed, Let's Encrypt autocert, or provided cert/key files), optional certificate fingerprint, TUN interface name, and paths to the `proxy`/`agent` binaries.
2. **Validates input** — IPv4 addresses, CIDR ranges, port ranges, TUN interface name, certificate files and fingerprint format are checked client-side before anything is generated, with inline error messages.
3. **Generates the full command sequence**, tailored to your chosen operator/pivot OS combination:
   - Start the Ligolo-ng proxy (operator)
   - Start the Ligolo-ng agent (pivot)
   - Create/verify the TUN interface (operator)
   - Add routes for the remote network(s) (operator)
   - Ligolo console commands to select the session, inspect interfaces, and start the tunnel
   - Verify routing
   - Test connectivity to a target through the tunnel
   - Example tool usage once routing is confirmed (nmap/curl/nc, or PowerShell equivalents on Windows)
   - Optional RustHound-CE step: a ready-to-run `rusthound-ce` command (correct long flags below) that collects AD data straight through the tunnel
   - Cleanup commands to tear everything back down
4. **"Load Example"** fills in a complete, valid sample lab configuration so you can see the tool work end-to-end before typing your own values.
5. **"Download Steps Taken"** exports a narrative `.txt` report (dated filename) describing what was done in plain prose plus a configuration summary — meant to be pasted straight into an assessment report.
6. Every generated command block is prefixed with a `# Run on <host> (<ip>)` line (or `REM ...` on Windows) and each step title names the host, so it is unambiguous where each command belongs.
7. Every generated command block has a **Copy** button (uses the Clipboard API).

## RustHound-CE integration

> Need only the collection command, without the tunnel steps? The [dedicated RustHound-CE command builder](https://mr-tomr.github.io/rusthound-command-builder/) covers the full auth/transport matrix on its own.

Fill in the optional **RustHound-CE** section (domain, LDAP username, auth method, DC IP, etc.) and the generated steps gain a runnable `rusthound-ce` command placed after connectivity is confirmed. It always uses the tool's canonical long flags — `--domain`, `--ldapusername`, `--ldappassword`, `--ldapip`, `--hashes`, `--kerberos`, `--ldaps`, `--transport`, `--collectionmethod`, `--computer-expiry-days`, `--smb-timeout`, `--host-timeout`, `--workers`, `--output`, `--zip` — so it matches current RustHound-CE releases (the short `-d/-u/-p` forms still work but the long names are unambiguous). Passwords and NTLM hashes are shell-quoted. Defaults favour a complete lab census (`All` collection, 365-day computer expiry, raised timeouts, modest worker count) so aged or slow hosts over the tunnel aren't silently skipped — `All` rather than `DCOnly`/`LdapOnly` keeps local admins, sessions and RDP/SMB reachability. Leave the domain blank to skip the step entirely. See [RustHound-CE](https://github.com/g0h4n/RustHound-CE) for the collector itself.

## OS-specific behavior

| Operator OS | TUN setup | Route command | Notes |
|---|---|---|---|
| Linux | `ip tuntap add` / `ip link set up` | `ip route add <cidr> dev <tun>` | Fully automatable — no manual placeholders |
| macOS | Placeholder guidance (macOS assigns `utun*` names automatically, so the tool can't predict the name) | `route -n add -net <cidr> -interface <TUN_INTERFACE>` | Substitute the real `utunN` name Ligolo reports |
| Windows | Placeholder guidance (install the Wintun driver with `wintun.dll` beside the binaries) | `route ADD <network> MASK <dotted-mask> 0.0.0.0 IF <INTERFACE_IDX>` | Netmask is computed automatically from your CIDR prefix; `<INTERFACE_IDX>` is the tunnel adapter index from `netsh int ipv4 show interfaces` |

Agent connect commands and certificate flags adjust automatically: self-signed mode uses `-selfcert` and, unless a fingerprint is pinned with `-accept-fingerprint`, `-ignore-cert`; Let's Encrypt mode uses `-autocert`; managed mode injects `-certfile`/`-keyfile`. Windows operator/pivot paths are switched to `proxy.exe`/`agent.exe` automatically.

## Why this is safe to run

This is a **static, offline-first HTML page** — there is no backend, no analytics, no external script/font/CSS dependency, and no data leaves your browser. It's suitable for air-gapped lab environments or restricted testing networks. Feel free to read `index.html` top to bottom before trusting it; it's a few hundred lines of vanilla HTML/CSS/JS.

## Intended use

Built for lab and training environments (e.g., HTB/THM-style labs, internal CTF/pentest labs, OSCP-style practice) to help participants learn the correct Ligolo-ng workflow and produce accurate documentation of the steps they took. It is not a Ligolo-ng replacement, wrapper, or automation tool — it only generates commands for you to review and run yourself.

## Contributing

Issues and PRs welcome — in particular, additional OS combinations, more validation tooling examples, or report-format tweaks.

## License

MIT — see [LICENSE](LICENSE).
