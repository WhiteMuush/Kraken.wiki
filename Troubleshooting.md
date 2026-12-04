# Troubleshooting

**`<tool> is missing: install it with ./install.sh, or add it to box.conf`**
The tool is not on `PATH`. Run `sudo ./install.sh`, or use the RedZone box. For subfinder and whois it is a warning and the step is skipped.

**`apt-get not found`** (from `install.sh`)
Not a Debian-family system. Install the listed packages with your package manager, or use the RedZone box.

**`no pinned download for subfinder on <arch>`**
Only amd64 and arm64 are pinned. Install subfinder by hand; recon runs without it.

**`checksum mismatch for subfinder`**
The download is not the pinned archive. Nothing was installed. Retry; if it persists, report it.

**`No raw socket: nmap runs a TCP connect scan.`**
Not an error. Not root, no NET_RAW, or rootless podman. Run as root, or the RedZone box with docker, for a SYN scan.

**`cannot reach <url>`**
`web` stopped before probing anything: check the URL, the scheme and the port.

**`no session named <name>`**
`report` reads an existing session. Run `./kraken.sh sessions` to list them, and check `KRAKEN_BASE_DIR`.

**`invalid <value>: ...`**
The value failed validation. See [Input Validation](Input-Validation).
