# Installation

`box.conf` is the single list of tools. Two ways to get them.

## Native (Debian, Ubuntu, Kali)

```bash
git clone https://github.com/WhiteMuush/Kraken.git
cd Kraken
./install.sh --dry-run     # shows what will be installed, changes nothing
sudo ./install.sh
```

- Debian packages from `packages=` through apt: nmap, bind9-dnsutils (dig), whois, iputils-ping, openssl, curl.
- subfinder 2.17.0 (not in Debian), downloaded and checked against its pinned SHA-256, installed as `/usr/local/bin/subfinder`. amd64 and arm64 only.
- Any failure stops the install and names the step. A second run changes nothing.

## Any other distribution

`install.sh` stops and prints the package list: install them with your package manager, and subfinder from <https://github.com/projectdiscovery/subfinder>. Or use RedZone below.

## RedZone box

[RedZone](https://github.com/WhiteMuush/RedZone) runs Kraken in a hardened Debian box on any Linux distribution, from the same `box.conf`:

```bash
cd /path/to/Kraken && redzone run .   # the first run registers the toolkit
redzone kraken                        # afterwards, from any folder
```

- The box grants NET_RAW on the host network for nmap.
- Rootless podman denies raw sockets on the host network: nmap then runs a TCP connect scan on its own.
- Sessions are kept in `~/.local/share/redzone/kraken/kraken_output/`.
